## Android
### 获取LinkedME_Key
`新用户`：在官网网站注册账号，注册后创建应用，在后台导航栏“`设置`”中查看LinkedME Key。
`老用户`：已经在官网网站注册账号，直接创建应用（可以创建多个应用），直接到导航栏“`设置`”中查看LinkedME Key。
### 获取LinkedME Android SDK
到官方网站下载LinkedME-Android-Deep-Linking-SDK,下载[Demo工程](https://github.com/WFC-LinkedME/LinkedME-Android-Deep-Linking-Demo),获取工程libs目录下的[LinkedME-Android-Deep-Linking-SDK-V1.0.\*.jar](https://github.com/WFC-LinkedME/LinkedME-Android-Deep-Linking-Demo/blob/master/LinkedME-Demo/libs)支持包。
### 导入LinkedME Android SDK
把下载的LinkedME-Android-Deep-Linking-SDK-V1.0.\*.jar文件放到项目libs文件夹下，并添加到项目依赖中。
### 配置AndroidManifest.xml
#### 添加LinkedME Key配置

```xml
<application
        android:name=".activity.LinkedMEDemoApp">
       <!-- LinkedME官网注册应用后,从"设置"页面获取该Key -->
        <meta-data
            android:name="linkedme.sdk.key"
            android:value="替换为后台设置页面中的LinkedME Key" />
</application>
```
#### 添加访问权限
集成LinkedME SDK需要开启的访问权限，权限说明如下表格所示：
```

----------------------------------------------------------------------
           权限	                           |    用途
----------------------------------------------------------------------
android.permission.INTERNET                |    访问网络
----------------------------------------------------------------------
android.permission.READ_PHONE_STATE        |	获取电话信息，为了获取手机的IMEI号
----------------------------------------------------------------------
android.permission.ACCESS_NETWORK_STATE    |	获取网络状态，是否联网
----------------------------------------------------------------------
android.permission.ACCESS_WIFI_STATE       |	获取WiFi状态
----------------------------------------------------------------------
android.permission.WRITE_EXTERNAL_STORAGE  |	写入外部存储
----------------------------------------------------------------------
```
添加代码如下：
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
  <!--LinkedME SDK 需要开启的权限-->
  <uses-permission android:name="android.permission.INTERNET" />
  <uses-permission android:name="android.permission.READ_PHONE_STATE" />
  <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
  <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
  <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
  </manifest>
```
#### 配置<intent-filter/>
在工程主页的Activity中添加，并为该Activity添加android:launchMode="singleTask"属性。
  1. URI Scheme方式；
  2. App Links方式；
> 注意事项：
  1 修改android:scheme；请在后台“设置”->“链接”中查看Android下的URI Scheme的值；
  2 修改android:pathPrefix；请在后台“设置”->“概览”中查看LinkedME App ID的值；

  LinkedME-Android-Deep-Linking-Demo代码如下所示：
```xml
<application
        android:name=".activity.LinkedMEDemoApp">
    <activity
         android:name=".activity.MainActivity"
         android:configChanges="orientation|keyboard"
         android:label="@string/app_name"
         android:launchMode="singleTask"
         android:screenOrientation="portrait">

         <!-- URI Scheme方式 在dashboard配置中,请保持与ios的URI Scheme相同 -->
         <!--
         如果程序已存在与此完全相同的data配置,即只包含scheme并且值完全相同,
         则需要考虑发起的intent会出现相同应用图标的选择对话框的情况
         参考集成文档:https://www.linkedme.cc/docs/page4.html#link1
         -->
         <intent-filter>
             <data android:scheme="lkmedemo" />

             <action android:name="android.intent.action.VIEW" />

             <category android:name="android.intent.category.DEFAULT" />
             <category android:name="android.intent.category.BROWSABLE" />
         </intent-filter>

         <!-- APP Links方式,Android 23版本及以后支持 -->
         <intent-filter android:autoVerify="true">
             <action android:name="android.intent.action.VIEW" />

             <category android:name="android.intent.category.DEFAULT" />
             <category android:name="android.intent.category.BROWSABLE" />

             <data
                 android:host="lkme.cc"
                 android:pathPrefix="/AfC"
                 android:scheme="https" />
             <data
                 android:host="lkme.cc"
                 android:pathPrefix="/AfC"
                 android:scheme="http" />
             <data
                 android:host="www.lkme.cc"
                 android:pathPrefix="/AfC"
                 android:scheme="https" />
             <data
                 android:host="www.lkme.cc"
                 android:pathPrefix="/AfC"
                 android:scheme="http" />
         </intent-filter>
     </activity>
     </application>
```
### *初始化LinkedME实例
在集成Application的类中onCreate()函数中，添加初始化LinkedME实例的代码。LinkedME-Android-Deep-Linking-Demo示例代码如下所示：
```java
public class LinkedMEDemoApp extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        try {
           if (BuildConfig.DEBUG){
               //设置debug模式下打印LinkedME日志
               LinkedME.getInstance(this).setDebug();
           }else{
               LinkedME.getInstance(this);
           }
       } catch (Exception e) {
           e.printStackTrace();
       }
    }
    }
```
### *解析深度链接

在公共Activity(所有Activity继承公共Activity)中集成解析深度链接代码,LinkedME-Android-Deep-Linking-Demo的BaseActivity示例代码如下所示：

- 解析深度链接并处理结果数据,根据参数不同进行不同页面跳转的处理
```java

public class BaseActivity extends AppCompatActivity {
/**
     * <p>解析深度链获取跳转参数，开发者自己实现参数相对应的页面内容</p>
     * <p>通过LinkProperties对象调用getControlParams方法获取自定义参数的HashMap对象,
     * 通过创建的自定义key获取相应的值,用于数据处理。</p>
     */
    LMSimpleInitListener simpleInitListener = new LMSimpleInitListener() {
        @Override
        public void onSimpleInitFinished(LMUniversalObject lmUniversalObject, LinkProperties linkProperties, LMError error) {
            try {
                Log.i(TAG, "开始处理deep linking数据... " + this.getClass().getSimpleName());
                if (error != null) {
                    Log.i("LinkedME-Demo", "LinkedME初始化失败. " + error.getMessage());
                } else {

                    //LinkedME SDK初始化成功，获取跳转参数，具体跳转参数在LinkProperties中，和创建深度链接时设置的参数相同；
                    Log.i("LinkedME-Demo", "LinkedME初始化完成");

                    if (linkProperties != null) {
                        Log.i("LinkedME-Demo", "Channel " + linkProperties.getChannel());
                        Log.i("LinkedME-Demo", "control params " + linkProperties.getControlParams());

                        //获取自定义参数封装成的hashmap对象
                        HashMap<String, String> hashMap = linkProperties.getControlParams();
                        //获取传入的参数,该key值View由集成方规定,请与web端商议
                        String view = hashMap.get("View");
                        String title = "";
                        String shareContent = "";
                        String url_path = "";
                        if (view != null) {
                            if (view.equals(getString(R.string.str_h5_apps))) {
                                title = getString(R.string.str_apps_name);
                                shareContent = getString(R.string.str_share_content_apps);
                                url_path = getString(R.string.str_path_apps);
                            } else if (view.equals(getString(R.string.str_h5_features))) {
                                title = getString(R.string.str_features_name);
                                shareContent = getString(R.string.str_share_content_features);
                                url_path = getString(R.string.str_path_features);
                            } else if (view.equals(getString(R.string.str_h5_intro))) {
                                title = getString(R.string.str_intro_name);
                                shareContent = getString(R.string.str_share_content_intro);
                                url_path = getString(R.string.str_path_intro);
                            }
                            //根据不同的参数进行页面跳转
                            openActivity(title, view, shareContent, url_path, ShareActivity.class);
                        }
                    }

                    if (lmUniversalObject != null) {
                        Log.i("LinkedME-Demo", "title " + lmUniversalObject.getTitle());
                        Log.i("LinkedME-Demo", "control " + linkProperties.getControlParams());
                        Log.i("ContentMetaData", "metadata " + lmUniversalObject.getMetadata());
                    }
                }
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    };
    }
```
- 初始化session
```java
public class BaseActivity extends AppCompatActivity {
 @Override
    protected void onStart() {
        super.onStart();
        Log.i(TAG, "onStart: " + this.getClass().getSimpleName());
        try {
            //如果消息未处理则会初始化initSession，因此不会每次都去处理数据，不会影响应用原有性能问题
            if (!LinkedME.getInstance().isHandleStatus()) {
                Log.i(TAG, "LinkedME +++++++ initSession... " + this.getClass().getSimpleName());
                //初始化LinkedME实例
                linkedME = LinkedME.getInstance();
                //初始化Session，获取Intent内容及跳转参数
                linkedME.initSession(simpleInitListener, this.getIntent().getData(), this);
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
    }
```
- 关闭session
```java
public class BaseActivity extends AppCompatActivity {
    @Override
    public void onStop() {
        super.onStop();
        Log.i(TAG, "onStop: " + this.getClass().getSimpleName());
        if (linkedME != null) {
            linkedME.closeSession(new LMReferralCloseListener() {
                @Override
                public void onCloseFinish() {
                }
            });
        }
    }
    }
```
- 用于处理Activity的launchMode为singleTask模式的情况
```java
public class BaseActivity extends AppCompatActivity {
@Override
    protected void onNewIntent(Intent intent) {
        Log.i(TAG, "onNewIntent: " + this.getClass().getSimpleName());
        simpleInitListener.reset();
        setIntent(intent);
    }
    }
```
### 创建深度链接

> 如果web端集成了web sdk,则无需客户端创建深度链接,此处可忽略

LinkedME SDK创建深度链接，必须传入链接的参数，用于区分App内不同的页面。比如唯品会商品详情页面的唯一标识为productId=230453452
```

------------------------------------------------------------------------------
参数名称   | 含义  |	功能
------------------------------------------------------------------------------
Channel	  | 渠道  | 表示深度链接的渠道，方便统计分析和追踪，例如微信、微博，百度等等；
------------------------------------------------------------------------------
Feature   | 特点  | 表示深度链接的特点，例如邀请，分享等等；
------------------------------------------------------------------------------
Tags	  | 标签	 | 表示深度链接的标签特性，自定义任何值；
------------------------------------------------------------------------------
Compagin  | 活动	 | 表示深度链接的活动，例如618，双11活动；
------------------------------------------------------------------------------
Stage     | 阶段 | 表示深度链接的阶段特性，比如第一版产品发布，第二版本测试等等；
------------------------------------------------------------------------------
```
```java
public class ShareActivity extends BaseActivity {

    public void share() {
/**创建深度链接*/
        //web服务器无法创建深度链接时,客户端可选择创建
        //深度链接属性设置
        LinkProperties properties = new LinkProperties();
        //渠道
        properties.setChannel("");  //微信、微博、QQ
        //功能
        properties.setFeature("Share");
        //标签
        properties.addTag("LinkedME");
        properties.addTag("Demo");
        //阶段
        properties.setStage("Live");
        //自定义参数,用于在深度链接跳转后获取该数据
        properties.addControlParameter("LinkedME", "Demo");
        properties.addControlParameter("View", loadUrl);
        LMUniversalObject universalObject = new LMUniversalObject();
        universalObject.setTitle(title);
        // 异步生成深度链接
        universalObject.generateShortUrl(ShareActivity.this, properties, new LMLinkCreateListener() {
            //https://www.lkme.cc/AfC/idFsW02l7
            @Override
            public void onLinkCreate(final String url, LMError error) {
                //deepLinkUrl创建返回的深度链接
                final UMImage image = new UMImage(ShareActivity.this, "https://www.linkedme.cc/homepage2.jpg");
                /**友盟分享化分享，分享的链接不单单是H5链接，而是携带深度链接的H5链接*/
                new ShareAction(ShareActivity.this).setDisplayList(SHARE_MEDIA.WEIXIN)
                .setShareboardclickCallback(new ShareBoardlistener() {
                    @Override
                    public void onclick(SnsPlatform snsPlatform, SHARE_MEDIA share_media) {

                        if (share_media == SHARE_MEDIA.WEIXIN) {
                            //微信
                            new ShareAction(ShareActivity.this)
                                    .setPlatform(share_media)
                                    .withText(shareContent)
                                    .withTitle("LinkedME" + title)
                                    .withMedia(image)
                                    //拼接深度链接,客户端将生成的深度链接值拼接到链接后
                                    .withTargetUrl(H5_URL + url_path + "?linkedme=" + url)
                                    .setCallback(umShareListener)
                                    .share();
                        }
                    }
                        }).open();
            }
        });
    }
}
```