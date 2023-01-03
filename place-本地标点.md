## 执行指令
> OverlayPlugin回调指令：`callOverlayHandler({call:'PostNamazu', c:'place', p:'{标点指令内容}'});`  
Triggernometry具名回调指令：`place`或`DoWaymarks`  
HTTP请求调用路径：`http://127.0.0.1:{你设置的端口}/place`  
标点指令内容为PaisleyPark所使用的标点Json字符串，例如`{"A":{"X":-63.199,"Y":18.0,"Z":-3.915,"Active":true}}`。

使用place指令，可以通过邮差在游戏中进行本地标点。  
本地标点功能兼容[PaisleyPark](https://github.com/LeonBlade/PaisleyPark)的标点格式，但是不会对场地ID、地图名等进行检查。  
只要端口号正确对应，无需修改即可继续使用原版PaisleyPark的标点指令。 
<details>
<summary>如图所示</summary>
<img width="600" src="https://github.com/Natsukage/Assets/blob/main/PostNamazu/images/%E8%81%94%E5%8A%A82.png"/>
</details>

邮差并不支持保存、导出标点等PaisleyPark的其他功能，也不支持小队标点。关于标点指令的具体格式，请参考PaisleyPark的[相关教程](https://github.com/LeonBlade/PaisleyPark/wiki/Triggernometry-Support-for-Paisley-Park)。

邮差会自动忽略标点指令中的非必须元素，例如`{"A":{"Active":false},"B":{"X":-63.199,"Y":18.0,"Z":-3.915,"Active":true}}`将会取消A标点，标记B标点，同时不会改动其他标点的状态。**此外，邮差会完全忽略原标点指令中的Id属性**

> 由于`Active`默认值即为`False`，以上语句可以进一步缩写为`{"A":{},"B":{"X":-63.199,"Y":18.0,"Z":-3.915,"Active":true}}`

## 标点暂存
将`save`指令发送至鲶鱼精邮差的place方法可以令鲶鱼精邮差暂存当前场地标点。  
随后可以使用`load`指令恢复之前保存的场地标点。  
当你希望在某些特定的场合下进行本地标点，并在使用完毕后恢复原本的场地标点的场合，可以使用这组指令。  
> 暂存的标点并不会本地保存，在ACT或鲶鱼精邮差退出后即会失效。  

> 使用`reset`指令可以重置（清除）已经保存的场地标点。在没有保存标点的状态下直接使用`load`指令时邮差不会有反应。
<details>
<summary>使用方法图例</summary>
<img width="600" src="https://github.com/Natsukage/Assets/blob/main/PostNamazu/images/%E6%9A%82%E5%AD%98.png"/>
</details>

## 清空标点
1.3.0.6版本后的邮差支持通过`clear`指令清空当前场地标点。使用方法和save、load相同。  
此指令的效果和直接发送`{"A":{},"B":{},"C":{},"D":{},"One":{},"Two":{},"Three":{},"Four":{}}`没有任何区别。