### 1. 在Azure active directory中添加SugarCRM应用
1. 在Azure管理页面左侧菜单中点击Active Directory
2. 在Directory列表中，点击进入你希望为其配置SAML单一登录的Directory
3. 点击页面上方的 **应用程序**，然后点击页面下方 **添加** 
4. 填写应用程序名称，类型选择 **WEB应用程序和/或WEB API**， 点击下一步
5. 填写应用程序的 **登陆URL** 和 **ID URI** ，这两项对于配置SAML单一登录没有影响，填写SugarCRM网站的URL，点击完成
![](https://github.com/frankyao47/aad-graphapi-flask-demo/blob/master/pic/sugarcrm_app_creation.png)
6. 点击进入刚创建的应用程序，点击 **配置** ，在 **回复URL** 中填写SugarCRM处理SAML登录的URL，点击保存完成修改。

### 2. 生成base-64编码格式证书
1. 点击进入新建的应用程序，点击页面下方的 **查看端点**
2. 复制 **联合元数据文档** 的URL地址，在浏览器中打开
![](https://github.com/frankyao47/aad-graphapi-flask-demo/blob/master/pic%2Fsugarcrm_endpoint.png)
3. 找到文档中包含在 **<X509Certificate></X509Certificate>** 中的字符串，打开记事本，将内容复制并保存为.cer后缀的证书格式
![](https://github.com/frankyao47/aad-graphapi-flask-demo/blob/master/pic%2Fsugarcrm_metadata.png)
4. 双击打开刚保存的证书，点击 **详细信息** ，点击 **复制到文件**
![](https://github.com/frankyao47/aad-graphapi-flask-demo/blob/master/pic%2Fsugarcrm_x509_generation_1.png)
5. 点击下一步，点击 **Base64 编码 X.509(.CER)(S)**
![](https://github.com/frankyao47/aad-graphapi-flask-demo/blob/master/pic%2Fsugarcrm_x509_generation_2.png)
6. 点击下一步，填写导出文件名，点击下一步，点击完成
7. 用记事本打开导出的文件，可以看到证书内容以“-----BEGIN CERTIFICATE-----”开始，“-----END CERTIFICATE-----”结束
![](https://github.com/frankyao47/aad-graphapi-flask-demo/blob/master/pic%2Fsugarcrm_x509.png)

### 3. 在SugarCRM中打开SAML登录验证
1. 需要从应用程序中获取的信息
    1. SAML-P登录端点
    2. X509证书，按照上一节步骤生成
    3. 客户端ID，应用程序的全局唯一标识符，在应用程序配置中查看
![](https://github.com/frankyao47/aad-graphapi-flask-demo/blob/master/pic%2Fsugarcrm_client_id.png)
2. 使用管理员账户登录sugarCRM，点击 **Admin**，点击 **Password Management**
![](https://github.com/frankyao47/aad-graphapi-flask-demo/blob/master/pic%2Fsugarcrm_password_management.png)
3. 勾选 **SAML Authentication** ，填写 **Login URL** (SAML-P登陆端点)和 **X509 Certificate**，点击Save保存
![](https://github.com/frankyao47/aad-graphapi-flask-demo/blob/master/pic%2Fsugarcrm_saml_authentication.png)
4. 打开SugarCRM应用源代码目录，在”modules/Users/authentication/SAMLAuthenticate/settings.php”，将$settings->issuer                         = "php-saml";中的php-saml替换为 **客户端ID** 值
