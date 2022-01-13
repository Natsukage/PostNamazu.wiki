> 此方法已经过时，建议使用前面提到的[具名回调方式](https://github.com/Natsukage/PostNamazu/wiki/%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95%EF%BC%88%E5%85%B7%E5%90%8D%E5%9B%9E%E8%B0%83%EF%BC%89)进行调用。  
但是此方法依然可用，可以用于配合Triggernometry以外的其他应用,以及兼容使用老方法编写的触发器。  
为避免和其他应用（例如PaisleyPark等）发生端口占用冲突，如无必要，则不建议再采用这种方式进行调用。  

启动程序后，**设置端口**并点击“启动”开始在指定端口监听。  
勾选“自动启动”选项后，每次启动ACT时，鲶鱼精邮差会自动启动监听。  
<details>
<summary>鲶鱼精邮差设置图例</summary>
<img width="600" src="https://github.com/Natsukage/Assets/blob/main/PostNamazu/images/%E9%B2%B6%E9%B1%BC%E7%B2%BE%E8%AE%BE%E7%BD%AE1.png"/>
</details>  

在Triggernometry中添加触发器，并将动作类型选择为“通用JSON动作”  
端点URL设置为`http://127.0.0.1:你设置的端口/command`  
有效负载发送设置为你要执行的文本指令，例如`/e 123`。  
测试触发后如果在游戏内看到提示文字即为配置成功。  
<details>
<summary>Triggernometry设置图例</summary>
<img width="600" src="https://github.com/Natsukage/Assets/blob/main/PostNamazu/images/%E9%AB%98%E7%BA%A7%E8%A7%A6%E5%8F%91%E5%99%A8%E8%AE%BE%E7%BD%AE.png"/>
</details>  

> 注意：使用此方法调用邮差时，邮差将会在主界面中的“端口”文本框中设置的端口上进行监听，不同的邮差客户端无法在同一端口启动监听。当点击“停止”后，邮差将无法接收到发往此端口的指令。  
> 配合触发器或第三方工具使用时，需要确保双方使用的端口为同一端口。