本文思路如下:  
1. socket协议的简介  
2. 介绍client与server之间的连接原理  
3. php中建立socket的过程详解  
4. 用一个聊天室作为实例讲解在php中如何使用socket  

## 1 socket协议的简介  
WebSocket是一个持久化的协议, 这是相对于http非持久化来说的.  
举个简单的例子，http1.0的生命周期是以request作为界定的，也就是一个request，一个response，  
对于http来说, 本次client与server的会话到此结束；  
而在http1.1中，稍微有所改进，即添加了keep-alive，也就是在一个http连接中可以进行多个request请求和多个response接受操作。  
然而在实时通信中，并没有多大的作用，http只能由client发起请求，server才能返回信息，即server不能主动向client推送信息，  
无法满足实时通信的要求。   
而WebSocket可以进行持久化连接，即client只需进行一次握手，成功后即可持续进行数据通信，  
值得关注的是WebSocket实现client与server之间全双工通信，即server端有数据更新时可以主动推送给client端。   

## 2 client与server之间的socket连接原理
1. 下面是一个掩饰client和server之间建立WebSocket连接时握手部分  
![](https://images2015.cnblogs.com/blog/880164/201609/880164-20160922105236215-979243098.jpg)

2. client与server建立socket时握手的会话内容, 即request与response  
- a. client建立WebSocket时向服务器端请求的信息  
```
　　GET /chat HTTP/1.1
　　Host: server.example.com
　　Upgrade: websocket //告诉服务器现在发送的是WebSocket协议
　　Connection: Upgrade
　　Sec-WebSocket-Key: x3JJHMbDL1EzLkh9GBhXDw== //是一个Base64 encode的值，这个是浏览器随机生成的，用于验证服务器端返回数据是否是WebSocket助理
　　Sec-WebSocket-Protocol: chat, superchat
　　Sec-WebSocket-Version: 13
　　Origin: http://example.com
```
- b. 服务器获取到client请求的信息后, 根据WebSocket协议对数据进行处理并返回, 其中要对Sec-WebSocket-Key进行加密等操作  
```
　　HTTP/1.1 101 Switching Protocols
　　Upgrade: websocket //依然是固定的，告诉客户端即将升级的是Websocket协议，而不是mozillasocket，lurnarsocket或者shitsocket
　　Connection: Upgrade
　　Sec-WebSocket-Accept: HSmrc0sMlYUkAGmm5OPpG2HaGWk= //这个则是经过服务器确认，并且加密过后的 Sec-WebSocket-Key,也就是client要求建立WebSocket验证的凭证
　　Sec-WebSocket-Protocol: chat
```

3. socket建立连接原理图
![](https://images2015.cnblogs.com/blog/880164/201609/880164-20160922110011434-111497318.jpg)

## 3 php中建立socket的过程详解
1. 在php中, client与server之间建立socket通信, 首先在php中创建socket并监听
``` php
    /**
     * 创建socket
     * @param $address
     * @param $port
     * @return resource
     */
    public function createSocket($address, $port) {
        $server = socket_create(AF_INET, SOCK_STREAM, SOL_TCP);
        socket_set_option($server, SOL_SOCKET, SO_REUSEADDR, 1); // 1表示接受所有的数据包
        socket_bind($server, $address, $port);
        socket_listen($server);
        return $server;
    }
``` 
2. 设计一个循环挂起WebSocket通道, 进行数据的接收, 处理和发送
``` php
    /**
     * 对创建的socket进行循环监听, 处理数据
     */
    public function run() {
        // 死循环, 直到socket断开
        while (true) {
            $changes = $this->sockets;
            $write = null;
            $except = null;

            /*
             * 这个函数时同时接收多个连接的关键, 我的理解它是为了阻塞程序继续往下执行.
             * socket_select ($sockets, $write = NULL, $except = NULL, NULL);
             *
             * $socket可以理解为一个数组, 这个数组中存放的时文件描述符. 当它有变化(就是由新消息到或者有客户端连接/断开)时,
             * socket_select函数才会返回, 继续往下执行.
             *
             * $write是监听是否有客户端写数据, 传入null是不关心是否由写变化.
             * $except是$sockets里面要被排除的元素, 传入null是"监听"全部.
             *
             * 最后一个参数是超时时间, 如果为0则立即结束;
             * 如果n>1则最多在n秒后结束, 如遇某一个连接有新动态, 则提前返回;
             * 如果为null: 如遇某一个连接有新动态, 则返回.
             */
            socket_select($changes, $write, $except, null);
            foreach ($changes as $sock) {
                // 如果有新的client连接进来
                if ($sock == $this->master) {

                    // 接收一个socket连接
                    $client = socket_accept($this->master);

                    // 给新连接进来的socket一个唯一的id
                    $key = uniqid();
                    $this->sockets[] = $client; // 将新连接进来的socket存进连接池
                    $this->users[$key] = [
                        'socket' => $client, // 记录新连接进来client的socket信息
                        'shou' => false // 标示该socket资源没有完成握手
                    ];
                } else { // client断开socket连接, 或者client发送信息
                    $len = 0;
                    $buffer = '';
                    // 读取该socket的信息, 注意: 第二个参数是引用传参即接收数据, 第三个参数是接收数据的长度
                    do {
                        $l = socket_recv($sock, $buf, 1000, 0);
                        $len += $l;
                        $buffer .= $buf;
                    } while ($l == 1000);

                    // 根据socket在user池里面查找相应的$k, 即健id
                    $k = $this->search($sock);

                    // 如果socket在user池里面查找相应的$k, 即健id
                    $k = $this->search($sock);

                    // 如果接收的信息长度小于7, 则该client的socket为断开连接
                    if ($len < 7) {
                        // 给该client的socket进行断开操作, 并在$this->sockets和$this->users里面进行删除
                        $this->send2($k);
                        continue;
                    }

                    // 判断该socket是否已经握手
                    if (!$this->users[$k]['shou']) {
                        // 如果没有握手, 则进行握手处理
                        $this->woshou($k, $buffer);
                    } else {
                        // 走到这里就是该client发送信息了, 对接收到的信息进行uncode处理
                        $buffer = $this->uncode($buffer, $k);
                        if ($buffer == false) {
                            continue;
                        }

                        // 如果不为空, 则进行消息推送操作
                        $this->send($k, $buffer);
                    }
                }
            }
        }
    }
```
3. 以上服务端完成的WebSocket的前期工作后, 就等着client连接进行, client创建WebSocket很简单, 代码如下
``` javascript
    var ws = new WebSocket("ws://ip:端口");

    // 握手监听函数
    ws.onopen = function() {
        // 状态为1证明握手成功, 然后把client自定义的名字发送过去
        if (so.readyState == 1) {
            // 握手成功后对服务器发送信息
            so.send('type=add&ming='+n);
        }
    };

    // 错误返回信息函数
    ws.onerror = function() {
        console.log("error");
    };

    // 监听服务器端推送的消息
    ws.onmessage = function() {
        console.log(msg);
    };

    // 断开WebSocket连接
    ws.onclose = function() {
        ws = false;
    };
```

## 4 聊天室实例代码
1. php部分
``` php
<?php
error_reporting(E_ALL);
set_time_limit(0);
date_default_timezone_set('Asia/shanghai');

class clsWebSocket {
    const LOG_PATH = '/tmp/';
    const LISTEN_SOCKET_NUM = 2;

    private $sockets = [];
    private $master;

    public function __construct($host, $port) {
        try {
            // 创建socket
            $this->master = socket_create(AF_INET, SOCK_STREAM, SOL_TCP);
            // 设置ip和端口重用， 在重启服务器后能重新使用此端口
            socket_set_option($this->master, SOL_SOCKET, SO_REUSEADDR, 1);
            // 绑定ip和端口
            socket_bind($this->master, $host, $port);
            // 监听连接
            socket_listen($this->master, self::LISTEN_SOCKET_NUM);
        } catch (Exception $e) {
            $err_code = socket_last_error();
            $err_msg = socket_strerror($err_code);

            $this->error([
                'err_init_server',
                $err_code,
                $err_msg
            ]);
        }
        $this->sockets[0] = ['resource' => $this->master];
        $pid = posix_getpid();
        $this->debug(["server: {$this->master} started, pid: {$pid}"]);

        while (true) {
            try {
                $this->doServer();
            } catch (Exception $e) {
                $this->error([
                    'err_do_server',
                    $e->getCode(),
                    $e->getMessage()
                ]);
            }
        }
    }

    private function doServer() {
        $write = $except = null;
        $sockets = array_column($this->sockets, 'resource');

        // select 函数使用传统的 select 模型，可读、写、异常的 socket 会被分别放入 $socket, $write, $except 数组中,
        // 然后返回 状态改变的 socket 的数目，如果发生了错误，函数将会返回 false.
        // 需要注意的是最后两个时间参数，它们只有单位不同，可以搭配使用，用来表示 socket_select 阻塞的时长，
        // 为0时此函数立即返回，可以用于轮询机制。 为 NULL 时，函数会一直阻塞下去,
        // 这里我们置 $tv_sec 参数为null，让它一直阻塞，直到有可操作的 socket 返回
        $read_num = socket_select($sockets, $write, $except, null);
        if (false === $read_num) {
            $this->error([
                'error_select',
                $err_code = socket_last_error(),
                socket_strerror($err_code)
            ]);
            return;
        }

        foreach ($sockets as $socket) {
            // 如果可读的是服务器socket， 则处理连接逻辑
            if ($socket == $this->master) {
                // 创建， 绑定， 监听后， accept函数将会接受socket要来的连接，
                // 一旦有一个连接成功， 将会返回一个新的socket资源用以交互，
                // 如果是一个多个连接的队列， 只会处理第一个，
                // 如果没有连接的话， 进程将会被阻塞， 直到连接上
                // 如果用set_socket_blocking或socket_set_noblock设置了阻塞, 会返回false
                // 返回资源后， 将会持续等待连接
                $client = socket_accept($this->master);
                if (false == $client) {
                    $this->error([
                        'err_accept',
                        $err_code = socket_last_error(),
                        socket_strerror($err_code)
                    ]);
                    continue;
                } else {
                    self::connect($client);
                    continue;
                }
            } else { // 如果可读的是其他已连接socket， 则读取其数据， 并处理应答逻辑
                $bytes = @socket_recv($socket, $buffer, 2048, 0);
                // 当客户端忽然中断时，服务器会接收到一个 8 字节长度的消息
                //（由于其数据帧机制，8字节的消息我们认为它是客户端异常中断消息），服务器处理下线逻辑，并将其封装为消息广播出去
                if ($bytes < 9) {
                    $recv_msg = $this->disconnect($socket);
                } else {
                    // 如果此客户端还未握手，执行握手逻辑
                    if (!$this->sockets[(int)$socket]['handshake']) {
                        self::handShake($socket, $buffer);
                        continue;
                    } else {
                        $recv_msg = self::parse($buffer);
                    }
                }
                // 在数组开头插入一个或多个单元
                array_unshift($recv_msg, 'receive_msg');
                $msg = self::dealMsg($socket, $recv_msg);

                $this->broadcast($msg);
            }
        }
    }

    /**
     * 将socket添加到已连接列表， 但握手状态留空
     * @param $socket
     */
    public function connect($socket) {
        // 获取socket的ip和端口， 存入ip和port
        socket_getpeername($socket, $ip, $port);
        $socket_info = [
            'resource' => $socket,
            'uname' => '',
            'handshake' => false,
            'ip' => $ip,
            'port' => $port,
        ];
        $this->sockets[(int)$socket] = $socket_info;
        $this->debug(array_merge(['socket_connect'], $socket_info));
    }

    /**
     * 客户端关闭连接
     * @param $socket
     *
     * @return array
     */
    private function disconnect($socket) {
        $recv_msg = [
            'type' => 'logout',
            'content' => $this->sockets[(int)$socket]['uname'],
        ];
        unset($this->sockets[(int)$socket]);

        return $recv_msg;
    }

    /**
     * 用公共握手算法握手
     * @param $socket
     * @param $buffer
     *
     * @return bool
     */
    public function handShake($socket, $buffer) {
        // 获取到客户端的升级密钥
        $line_with_key = substr($buffer, strpos($buffer, 'Sec-WebSocket-Key:') + 18);
        $key = trim(substr($line_with_key, 0, strpos($line_with_key, "\r\n")));

        // 生成升级密钥， 并拼接websocket升级头
        $upgradeKey = base64_encode(sha1($key . '258EAFA5-E914-47DA-95CA-C5AB0DC85B11', true)); // 升级key的算法
        $upgradeMsg = "HTTP/1.1 101 Switching Protocols\r\n";
        $upgradeMsg .= "Upgrade: websocket\r\n";
        $upgradeMsg .= "Sec-WebSocket-Version: 13\r\n";
        $upgradeMsg .= "Connection: Upgrade\r\n";
        $upgradeMsg .= "Sec-WebSocket-Accept:" . $upgradeKey . "\r\n\r\n";

        // 向socket写入升级信息
        socket_write($socket, $upgradeMsg, strlen($upgradeMsg));
        $this->sockets[(int)$socket]['handshake'] = true;

        socket_getpeername($socket, $ip, $port);
        $this->debug([
            'hand_shake',
            $socket,
            $ip,
            $port
        ]);

        // 向客户端发送握手成功消息， 以触发客户端发送用户名动作
        $msg = [
            'type' => 'handshake',
            'content' => 'done',
        ];
        $msg = $this->build(json_encode($msg));

        // test
        $this->log($msg);

        socket_write($socket, $msg, strlen($msg));

        return true;
    }

    /**
     * 广播消息
     * @param $data
     */
    public function broadcast($data) {
        foreach ($this->sockets as $socket) {
            if ($socket['resource'] == $this->master) {
                continue;
            }
            socket_write($socket['resource'], $data, strlen($data));
        }
    }

    // ==

    /**
     * 解析数据
     *
     * @param $buffer
     *
     * @return bool|string
     */
    private function parse($buffer) {
        $decoded = '';
        $len = ord($buffer[1]) & 127;
        if ($len === 126) {
            $masks = substr($buffer, 4, 4);
            $data = substr($buffer, 8);
        } else if ($len === 127) {
            $masks = substr($buffer, 10, 4);
            $data = substr($buffer, 14);
        } else {
            $masks = substr($buffer, 2, 4);
            $data = substr($buffer, 6);
        }
        for ($index = 0; $index < strlen($data); $index++) {
            $decoded .= $data[$index] ^ $masks[$index % 4];
        }
        return json_decode($decoded, true);
    }
    /**
     * 将普通信息组装成websocket数据帧
     *
     * @param $msg
     *
     * @return string
     */
    private function build($msg) {
        $frame = [];
        $frame[0] = '81';
        $len = strlen($msg);
        if ($len < 126) {
            $frame[1] = $len < 16 ? '0' . dechex($len) : dechex($len);
        } else if ($len < 65025) {
            $s = dechex($len);
            $frame[1] = '7e' . str_repeat('0', 4 - strlen($s)) . $s;
        } else {
            $s = dechex($len);
            $frame[1] = '7f' . str_repeat('0', 16 - strlen($s)) . $s;
        }
        $data = '';
        $l = strlen($msg);
        for ($i = 0; $i < $l; $i++) {
            $data .= dechex(ord($msg{$i}));
        }
        $frame[2] = $data;
        $data = implode('', $frame);
        return pack("H*", $data);
    }
    /**
     * 拼装信息
     *
     * @param $socket
     * @param $recv_msg
     *          [
     *          'type'=>user/login
     *          'content'=>content
     *          ]
     *
     * @return string
     */
    private function dealMsg($socket, $recv_msg) {
        $msg_type = $recv_msg['type'];
        $msg_content = $recv_msg['content'];
        $response = [];
        switch ($msg_type) {
            case 'login':
                $this->sockets[(int)$socket]['uname'] = $msg_content;
                // 取得最新的名字记录
                $user_list = array_column($this->sockets, 'uname');
                $response['type'] = 'login';
                $response['content'] = $msg_content;
                $response['user_list'] = $user_list;
                break;
            case 'logout':
                $user_list = array_column($this->sockets, 'uname');
                $response['type'] = 'logout';
                $response['content'] = $msg_content;
                $response['user_list'] = $user_list;
                break;
            case 'user':
                $uname = $this->sockets[(int)$socket]['uname'];
                $response['type'] = 'user';
                $response['from'] = $uname;
                $response['content'] = $msg_content;
                break;
        }
        return $this->build(json_encode($response));
    }

    /**
     * 记录debug信息
     *
     * @param array $info
     */
    private function debug(array $info) {
        $time = date('Y-m-d H:i:s');
        array_unshift($info, $time);

        // 为数组的每个元素应用回调函数
        $info = array_map('json_encode', $info);
        // implode - 将一个一维数组的值转化为字符串
        file_put_contents(self::LOG_PATH . 'websocket_debug.log',
            implode(' | ', $info) . "\r\n", FILE_APPEND);
    }

    private function error(array $info) {
        $time = date('Y-m-d H:i:s');
        array_unshift($info, $time);

        $info = array_map('json_encode', $info);
        file_put_contents(self::LOG_PATH . 'websocket_error.log',
            implode(' | ', $info) . "\r\n", FILE_APPEND);
    }

    private function log($content) {
        $time = date('Y-m-d H:i:s');
        $file = self::LOG_PATH . 'websocket.log';
        file_put_contents($file, $content . "\n", FILE_APPEND);
    }
}

$ws = new clsWebSocket('127.0.0.1', 8080);
```
2. client部分
``` javascript
<!DOCTYPE html>
<html>
<head>
    <title></title>
    <meta http-equiv="content-type" content="text/html;charset=utf-8">
    <style>
        p {
            text-align: left;
            padding-left: 20px;
        }
    </style>
</head>
<body>
<div style="width: 800px;height: 600px;margin: 30px auto;text-align: center">
    <h1>websocket聊天室</h1>
    <div style="width: 800px;border: 1px solid gray;height: 300px;">
        <div style="width: 200px;height: 300px;float: left;text-align: left;">
            <p><span>当前在线:</span><span id="user_num">0</span></p>
            <div id="user_list" style="overflow: auto;">

            </div>
        </div>
        <div id="msg_list" style="width: 598px;border: 1px solid gray; height: 300px;overflow: scroll;float: left;">

        </div>
    </div>
    <br>
    <textarea id="msg_box" rows="6" cols="50" onkeydown="confirm(event)"></textarea><br>
    <input type="button" value="发送" onclick="send()">
</div>
</body>
</html>

<script type="text/javascript">
    // 存储用户名到全局变量, 握手陈公后发送给服务器
    var uname = prompt('请输入用户名', 'user' + uuid(8, 16));
    var ws = new WebSocket("ws://127.0.0.1:8080");
    ws.onopen = function () {
        var data = "系统消息: 建立连接成功";
        listMsg(data);
    };

    /**
     * 分析服务器返回信息
     *
     * msg.type: user 普通信息； system 系统信息； handshake 握手信息； login 登陆信息； logout 退出信息；
     * msg.from: 消息来源
     * msg.content: 消息内容
     * @param e
     */
    ws.onmessage = function (e) {
        var msg = JSON.parse(e.data);
        var sender, user_name, name_list, change_type;

        switch (msg.type) {
            case 'system':
                sender = '系统消息:';
                break;
            case 'user':
                sender = msg.from + ': ';
                break;
            case 'handshake':
                var user_info = {'type': 'login', 'content': uname};
                sendMsg(user_info);
                return;
            case 'login':
            case 'logout':
                user_name = msg.content;
                name_list = msg.user_list;
                change_type = msg.type;
                dealUser(user_name, change_type, name_list);
                return;
        }

        var data = sender + msg.content;
        listMsg(data);
    };

    ws.onerror = function () {
        var data = "系统消息：出错了， 请退出重试.";
        listMsg(data);
    };

    /**
     * 在输入框架内按下回车键时发送消息
     * @param event
     * @returns {boolean}
     */
    function confirm(event) {
        var key_num = event.keyCode;
        if (13 == key_num) {
            send();
        } else {
            return false;
        }
    }

    /**
     * 发送并晴空消息输入框内的消息
     */
    function send() {
        var msg_box = document.getElementById("msg_box");
        var content = msg_box.value;
        var reg = new RegExp("\r\n", "g");
        content = content.replace(reg, "");
        var msg = {'content': content.trim(), 'type': 'user'};
        sendMsg(msg);
        msg_box.value = '';
    }

    /**
     * 将消息内容添加到输入框中， 并将滚动条滚动到最下方
     * @param data
     */
    function listMsg(data) {
        var msg_list = document.getElementById("msg_list");
        var msg = document.createElement("p");

        msg.innerHTML = data;
        msg_list.appendChild(msg);
        msg_list.scrollTop = msg_list.scrollHeight;
    }

    function dealUser(user_name, type, name_list) {
        var user_list = document.getElemtnById("user_list");
        var user_num = document.getElementById("user_num");
        while (user_list.hasChildNodes()) {
            user_list.removeChild(user_list.firstChild);
        }

        for (var index in name_list) {
            var user = document.createElement("p");
            user.innerHTML = name_list[index];
            user_list.appendChild(user);
        }
        user_num.innerHTML = name_list.length;
        user_list.scrollTop = user_list.scrollHeight;

        var change = type == 'login' ? '上线' : '下线';

        var data = '系统消息: ' + user_name + ' 已' + change;
        listMsg(data);
    }

    function sendMsg(msg) {
        var data = JSON.stringify(msg);
        ws.send(data);
    }

    function uuid(len, radix) {
        var chars = '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz' . split('');
        var uuid = [], i;
        radix = radix || chars.length;

        if (len) {
            for (i = 0; i < len; i++) uuid[i] = chars[0 | Math.random() * radix];
        } else {
            var r;

            uuid[8] = uuid[13] = uuid[18] = uuid[23] = '-';
            uuid[14] = '4';

            for (i = 0; i < 36; i++) {
                if (!uuid[i]) {
                    r = 0 | Math.random() * 16;
                    uuid[i] = chars[(i == 19) ? (r & 0x3) | ox8 : r];
                }
            }
        }

        return uuid.join('');
    }

</script>
```

参考连接: https://www.cnblogs.com/jiangzuo/p/5896301.html