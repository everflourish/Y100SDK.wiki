
|标题|内容|
|------   | ------   |
|接口地址|/third/api/core/find_info/nologin?key=timestamp=&sign=|
|提交方式|POST|

### 返回参数
|字段|类型|描述|
|--------   | -----   |-----   |
|resultCode|Varchar(32)|判断接口状态返回值<br>000000I：接口调用成功<br>999999E：系统异常|
|以下字段只有在resultCode=000000I时才返回|
|orgs|数组|查询数据|
|orgId|int|机构ID|
|orgNo|String|机构编号|
|orgName|String|机构名称|
|userId|String|用户ID|

### 正确返回参数示例
<pre>
{
    "orgs": [
        {
            "orgId": 854,
            "orgNo": "9701",
            "orgName": "接口"
        },
        {
            "orgId": 855,
            "orgNo": "6141",
            "orgName": "Y100测试机构"
        }
    ],
    "userId": "402880c16223204101622337b0e90000",
    "resultCode": "000000I"
}
</pre>

### 接口示例：
![](https://www.yeah100.net/files/imgs/test/24997995998930763603635166417193.png)
![](https://www.yeah100.net/files/imgs/test/33118944323535505162611929956246.png)