功能特性 | noradle-nodejs-client |  fcgi/scgi  |  raw-http
--------|------|-------------|----------
路由/routing |  
  - 支持 url_pattern 配置 | 是 | 不支持  | 不支持
  - 支持设置 x$pos | 在nodejs设置 | 在nginx配置 | 在db内配置
  - 在x$before中设置x$prog | 支持 | 支持 | 支持
输入/input |
  - http头接受 | 支持 | 支持 | 支持
  - cookies 解析 | 支持库外解析 |  支持库外解析 |  只能在库内解析
  - 查询串解析 | 支持库外解析，<br/>额外能保留传递之前的key-value内容 <br/>额外支持上传文件分析 | 支持库外解析？ | 只能库内解析
输出/output |
  - 服务端转码 resultsets to json | 支持 | 不支持 | 不支持
  - 服务端模板带入 | 支持 | 不支持 | 不支持
  - 服务端响应压缩 |  受plsql控制的压缩  |  受nginx配置控制的压缩  |  不支持压缩
  - content-md5 校验码生成 | 支持 | 不支持 | 不支持
  - feedback一体化输出 | 支持 | 不支持 | 不支持
  - 独立style流 | 支持 | 不支持 | 不支持