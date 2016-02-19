aad-graphapi-flask-demo是一个基于python flask的简单的web应用程序，它使用Azure AD进行单一登录，并且在登录成功后调用Azure Graph API获取并显示当前用户以及登录用户所在租户的全体用户所有信息。

### 1. 在Azure AD中添加并配置应用程序
1. 参考[为SugarCRM配置 Azure Active Directory 单一登录](https://github.com/frankyao47/aad-graphapi-flask-demo/wiki/%E4%B8%BASugarCRM%E9%85%8D%E7%BD%AE-Azure-Active-Directory-%E5%8D%95%E4%B8%80%E7%99%BB%E5%BD%95)中第一步在Azure AD中添加应用程序
2. 在 **配置** 页面配置应用程序
    1. 填写应用程序回复URL，在当前的Demo中应将其值设为：http://localhost:5000/auth
    2. 生成 **密钥** 并记录下密钥值（保存设置后会显示密钥，在离开页面后无法再次获取密钥值）
    3. 配置 **应用程序ID URI** 值为Directory中经验证的域名（e.g.：https://\<your_tenant\>.partner.onmschina.cn）
    4. 选择应用程序为**多租户**的
    5. 添加应用程序需要请求的其他应用的权限：Graph API对应**Windows Azure Active Directory**，在**委托的权限**中添加请求权限：Enable sign-on and read users' profiles (preview)以及Access your organization's directory (preview)，两项权限分别对应个人用户信息以及租户相关信息获取（**应用程序权限**和**委托权限**的区别见**参考文档**）
    6. 保存配置，效果如下
![](https://github.com/frankyao47/aad-graphapi-flask-demo/blob/master/pic%2Fapp_config.png)

### 2. 配置aad-graphapi-flask-demo应用程序
1. 打开app.py文件，将**client_id**，**client_secret**值替换为应用程序对应的**客户端ID**及**密钥**值

### 3. 应用程序功能介绍
1. 运行应用程序：`python app.py`
2. 使用Azure AD进行单一登录
    1. 打开浏览器，输入网址：http://localhost:5000
    2. 应用程序所在租户用户访问应用程序
        1. 用户点击**login**登录
        2. 浏览器跳转至Azure登录页面，用户输入用户名及密码进行登录验证
![](https://github.com/frankyao47/aad-graphapi-flask-demo/blob/master/pic%2Fapp_azure_login.png)
        3. 验证成功，浏览器跳转回主页（注意：一旦管理员在Azure AD租户中注册应用程序成功后，即默认租户中所有成员已经同意该应用程序的授权请求，因此用户登录不会出现授权页面）
    3. 其他租户用户访问应用程序
        1. 租户管理员点击**admin_signup**注册
        2. 浏览器跳转至Azure登录页面，管理员输入用户名及密码进行登录验证
        3. 验证成功，页面提示是否替租户所有用户同意应用程序的授权请求，点击接受
![](https://github.com/frankyao47/aad-graphapi-flask-demo/blob/master/pic%2Fapp_azure_auth.png)
        4. 授权成功，浏览器跳转回主页
        5. 租户用户点击**login**登录（注意：在当前应用配置下，只有在租户管理员授权成功后，租户用户才可以登录应用程序，例外：当应用程序只请求Enable sign-on and read users' profiles (preview)的权限时，普通用户可以跳过管理员直接授权，因为该权限请求的内容只和用户自身相关）
3. 调用Graph API接口
    1. 个人信息显示：登录成功后，浏览器跳转至应用程序主页：http://localhost:5000/user/me，应用程序后台会请求Graph API返回个人信息（需要Enable sign-on and read users' profiles (preview)授权）
    2. 租户所有用户信息显示：用户点击**All_users**链接，浏览器跳转至http://localhost:5000/user/me，应用程序后台会调用Graph API请求获取租户所有用户信息（需要Access your organization's directory review)授权）
    

### 4. Oauth授权访问流介绍
1. [授权代码授予流图](https://msdn.microsoft.com/zh-CN/library/azure/dn645542.aspx)中介绍了应用程序如何通过授权访问相应资源（Graph API）的流程




### 参考文档
1. Azure Active Directory Oauth授权代码授予流：[https://msdn.microsoft.com/zh-CN/library/azure/dn645542.aspx](https://msdn.microsoft.com/zh-CN/library/azure/dn645542.aspx)
2. Azure Graph api 接口：[https://msdn.microsoft.com/zh-cn/library/azure/ad/graph/api/api-catalog](https://msdn.microsoft.com/zh-cn/library/azure/ad/graph/api/api-catalog)
3. Build a multi-tenant SaaS web application using Azure AD & OpenID Connect： [https://github.com/Azure-Samples/active-directory-dotnet-webapp-multitenant-openidconnect](https://github.com/Azure-Samples/active-directory-dotnet-webapp-multitenant-openidconnect)
4. 应用程序权限和委托权限的区别：[http://stackoverflow.com/questions/31404128/azure-ad-app-application-permissions-vs-delegated-permissions](http://stackoverflow.com/questions/31404128/azure-ad-app-application-permissions-vs-delegated-permissions)