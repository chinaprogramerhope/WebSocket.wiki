本文思路如下:  
1. socket协议的简介  
2. 介绍client与server之间的连接原理  
3. 服务端设计, php中建立socket的过程详解  
4. 客户端设计
5. 用一个聊天室作为实例讲解在php中如何使用socket  

## 1 socket协议的简介  
WebSocket 不是一门技术，而是一种全新的协议。它应用 TCP 的 Socket（套接字），为网络应用定义了一个新的重要的能力：   
客户端和服务器端的双全工传输和双向通信。是继 Java applets、 XMLHttpRequest、 Adobe Flash,、ActiveXObject、  
各类 Comet 技术之后，服务器推送客户端消息的新趋势。  

与http的关系  
在网络分层上，websocket 与 http 协议都是应用层的协议，它们都是基于 tcp 传输层的，但是 websocket 在建立连接时，  
是借用 http 的 101 switch protocol 来达到协议转换（Upgrade）的，从 HTTP 协议切换成 WebSocket 通信协议,这个动作协议中称“握手”；  
握手成功后，websocket 就使用自己的协议规定的方式进行通讯，跟 http 就没有关系了。     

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
- c. 数据传输
websocket 有自己规定的数据传输格式，称为 帧（Frame），下图是一个数据帧的结构，其中单位为bit：  
```
  0                   1                   2                   3
  0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
 +-+-+-+-+-------+-+-------------+-------------------------------+
 |F|R|R|R| opcode|M| Payload len |    Extended payload length    |
 |I|S|S|S|  (4)  |A|     (7)     |             (16/64)           |
 |N|V|V|V|       |S|             |   (if payload len==126/127)   |
 | |1|2|3|       |K|             |                               |
 +-+-+-+-+-------+-+-------------+ - - - - - - - - - - - - - - - +
 |     Extended payload length continued, if payload len == 127  |
 + - - - - - - - - - - - - - - - +-------------------------------+
 |                               |Masking-key, if MASK set to 1  |
 +-------------------------------+-------------------------------+
 | Masking-key (continued)       |          Payload Data         |
 +-------------------------------- - - - - - - - - - - - - - - - +
 :                     Payload Data continued ...                :
 + - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - +
 |                     Payload Data continued ...                |
 +---------------------------------------------------------------+
```

## 3 php中建立socket的过程详解
1. socket建立连接原理图
![](https://images2015.cnblogs.com/blog/880164/201609/880164-20160922110011434-111497318.jpg)

2. php实现websocket的话, 主要是应用php的socket函数库:  
php的socket函数库跟c语言的socket函数非常类似, 以前翻过一遍apue, 所以觉得还好理解.  
在php手册中看一遍socket函数, 会对php的socket编程有一定的认识.  

文件描述符  
忽然提及'文件描述符', 大家可能会有些奇怪.  
但作为服务器, 是必须要对已经连接的socket进行存储和识别的. 每一个socket代表一个用户, 如何关联和查询用户信息  
与socket的对应就是一个问题了, 这里便应用了关于文件描述符的一点小技巧/   
我们直到linux是'万物皆文件'的, c语言的socket的实现便是一个个的'文件描述符', 这个文件描述符一般是打开文件的  
顺序递增的int数值, 从0一直递增(当然系统是有限制的).  每一个socket都对应一个文件, 读写socket都是操作对应的文件,  
所以也能像文件系统一样应有read和write函数.  
tips: linux中, 标准输入对应的是文件描述符0; 标准输出对应的是文件描述符是1; 标准错误对应的文件描述符是2;  
所以我们可以时与哦嗯0, 1, 2对输入输出重定向.  
那么类似c socket的php scoket自然也继承了这一点, 它创建的socket也是类型为int, 值为4, 5之类的资源类型.  
我们可以使用(int)或intval()函数把socket转换为一个唯一的id, 从而可以实现用一个'类索引数组'来存储socket资源和对应的用户信息;  
结果类似:  
``` php
$connected_sockets = array(
    (int)$socket => array(
        'resource' => $socket,
        'name' => $name,
        'ip' => $ip,
        'port' => $port,
        ...
    )
)
```
3. 创建服务器socket. 在php中, client与server之间建立socket通信, 首先在php中创建socket并监听.    
下面是一段创建服务器 socket 的代码：
``` php
// 创建一个tcp socket, 此函数的可选值在官方文档中写的十分详细
$this->master = socket_create(AF_INET, SOCK_STREAM, SOL_TCP);
// 设置ip和端口重用, 在重启服务器后能重新使用此端口
socket_set_option($this->master, SOL_SOCKET, SO_REUSEADDR, 1);
// 将ip和端口绑定在服务器socket上
socket_bind($this->master, $host, $port);
// listen函数使主动连接套接接口变为被动连接套接口, 使得此socket能被其他socket访问, 从而实现服务器功能.  
// 后面的参数则是自定义的待处理socket最大书目, 并发高的情况下, 这个值可以设置大一点, 虽然它也受系统环境的约束.
socket_listen($this->master, self::LISTEN_SOCKET_NUM);
``` 
这样, 我们就得到一个服务器socket, 当有客户端连接到此socket上时, 他将改变状态为可读, 那就看接下来服务器的处理逻辑了.  

4. 服务器逻辑. 设计一个循环挂起WebSocket通道, 进行数据的接收, 处理和发送
这里着重讲一下socket_select($read, $write, $except, $tv_sec[, $tv_usec])  
select函数使用传统的select模型, 可读, 写, 异常的socket会被分别放入$socket, $write, $except数组中,   
然后返回状态改变的socket的数目, 如果发生了错误, 函数将会返回false.  

需要注意的是最后两个时间参数, 它们只有单位不同, 可以搭配使用, 用来表示socket_select阻塞的时长, 为0时此函数立即返回,  
可以用于轮询机制. 为null时, 函数会一直阻塞下去, 这里我们置$tv_sec参数为null, 让它一直阻塞, 直到有可操作的socket返回.  

下面是服务器的主要逻辑:   
``` php
while (true) {
    try {
        $write = $except = null;
        $sockets = array_column($this->sockets, 'resource');
        $read_num = socket_select($sockets, $write, $except, null);

        foreach ($sockets as $socket) {
            // 如果可读的是服务器socket， 则处理连接逻辑
            if ($socket == $this->master) {
                // socket_accept()接收客户端连接, 并返回一个客户端socket, 错误时返回false
                $client = socket_accept($this->master);
                self::connect($client);
                continue;
            } else { // 如果可读的是其他已连接socket， 则读取其数据， 并处理应答逻辑
                // socket_recv()从socket中接收长度为len的字节的数据, 并保存在$buffer中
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

                // 广播消息
                $this->broadcast($msg);
            }
        }
    } catch (Exception $e) {
        
    }
}
```
这里只是服务器处理消息的基础代码, 日志记录和异常处理都略过了, 而且还有些数据帧解析和封装的方法, 具体在下面的聊天室代码中.  
此外, 为了便于服务端与客户端的交互, 我自己定义了json类型的消息格式, 形似:  
``` php
$msg = [
    'type' => $msg_type, // 有普通消息，上下线消息，服务器消息
    'from' => $msg_resource, // 消息来源
    'content' => $msg_content, // 消息内容
    'user_list' => $uname_list, // 便于同步当前在线人数与姓名
    ];
```
### 4. 客户端. 以上服务端完成的WebSocket的前期工作后, 就等着client连接进行, client创建WebSocket很简单, 代码如下
1. 
``` javascript
    // 创建一个websocket连接
    var ws = new WebSocket("ws://127.0.0.1:8080");

    // websocket创建成功事件
    ws.onopen = function() {
    };

    // websocket接收到消息事件
    ws.onmessage = function (e) {
      var msg = JSON.parse(e.data);
    };

    // websocket错误事件
    ws.onerror = function () {
    };
```
发送消息也很简单, 直接调用ws.send(msg)方法就行了.  

2. 页面功能  
页面部分主要是让用户用起来方便, 这里给消息框textarea添加了一个键盘监控事件, 当用户按下回车键时直接发送消息:  
``` javascript
    function confirm(event) {
        var key_num = event.keyCode;
        if (13 == key_num) {
            send();
        } else {
            return false;
        }
    }
```
还有用户打开客户端时生成一个默认唯一用户名;  
然后是一些对数据的解析构造, 对客户端页面的更新, 详细看下面的聊天室客户端代码.   

3. 用户名异步处理
这里不得不提以下用户登陆时确定用户名时的一个小问题, 我原来是想在客户端创建一个连接后直接发送用户名到服务器,  
可是控制台报出了"websocket仍在连接中或以关闭"的错误信息.  
`Uncaught DOMException: Failed to execute 'send' on 'WebSocket': Still in CONNECTING state.`  
考虑到连接可能还没处理好, 我就实现了sleep方法等了一秒再发送用户名, 可是错误仍然存在.  
后来想到js的单线程阻塞机制, 才明白使用sleep一直阻塞也是没有用个的, 利用好js的事件机制才是王道: 于是在服务器端  
添加逻辑, 在握手成功后, 向客户端发送握手已成功的消息; 客户端先将用户名存入一个全局变量, 接收到服务器的握手成功  
的提醒消息后再发送用户名, 于是成功在第一时间更新用户名.  

## 5 聊天室实例代码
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

参考连接: http://www.cnblogs.com/zhenbianshu/p/6111257.html