# YantPMEBypassSig
PMShook绕过签名效验 部分代码打滑MT绕过签名效验
使用方法：

将Axml的Application入口替换成
...
android:name="yantwork.pmsbypasssignature.HookApplication"
...
<meta-data
            android:name="REAL_APPLICATION_CLASS_NAME"
            android:value="android.app.Application" />  <!--替换为应用原application入口 如果没有的话保持默认即可-->
            
仅用于测试自己apk签名验证强度
