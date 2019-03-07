<br>

<h2 align="center"><font color="#B0E2FF">更新架构声明1.1</font></h2>

<br>

> ### 全局更新
>
> ```mermaid
> graph LR
>    id2(1.EPC-simple文件) -.新增'PERCEPTION_FRAME' .-> id1>添加至EPC_FRAME_subject中]
>    id4(2.colony_frame_slave文件) -.新增'else否定判断' .-> id3>添加至auto_read_conf中]
>    id6(3.paho本地端获取EMQ消息文件) -.新增'conf_read函数' .-> id5>添加至该文件中]
>    id8(4.多数架构调整) -.新增/修改/删除 .-> id7>至下一个更新声明前]
>    
> ```



<br>

> ### 1. 局部更新
>
> ```python
> def conf_read():
>     colony_frame_auto = epc.Colony_Frame_Auto()
>     colony_frame_auto.colony_frame_fb(fb='EPC-simple.conf')
>     list_body = colony_frame_auto.colony_frame_slave('PERCEPTION_FRAME')
>     print(list_body)
>     return [list_body['info_server_ip'], int(list_body['info_server_port'])]
> ```
>
> <hr>
>
> `conf_read()`该函数将添加至从级文件中去，所有服务配置项支持热修改。

<hr>

