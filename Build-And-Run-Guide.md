Agora WebGL Build And Run Guide

1.  Open the Unity project.
2.  If platform is not set to WebGL, switch platform to WebGL

![webgl platform](https://user-images.githubusercontent.com/1261195/180060312-90276e8f-cf3c-411f-8dbc-211d0d98e9a8.png)


3.  Open PlayerSettings > Player > Resolution and Presentation.  
    If the Unity version is one of the following 2017, 2018 and 2019, select AgoraTemplate
![agora template](https://user-images.githubusercontent.com/1261195/180060396-8a80989a-d0d9-4762-8d64-b0b27a7bb4d8.png)


If the Unity version is 2020 or above then AgoraTemplate2020 needs to be selected. Note only LTS are verified for each release. There is no guarantee that the SDK runs on alpha versions of Unity.

![agora template 2020](https://user-images.githubusercontent.com/1261195/180060476-fc7c50c8-4849-4df1-9a4f-f400bf0f13ab.jpeg)


4.  Start the build process using Build and Run. Note that Unity built-in server works on 2020, but doesn’t seem to work on 2017. Please see the Tips section.

![webgl build](https://user-images.githubusercontent.com/1261195/180060529-69df809d-6631-436c-932a-a98f9ec4d01c.png)

5.  If the build is successful, the console should have no errors.

![built resuit](https://user-images.githubusercontent.com/1261195/180060550-284eb145-a4a8-4690-9843-042c5942489b.png)

Your WebGL project should be running on the default Web browser. We highly encourage the use of Google Chrome as the browser.

## Tips on running WebGL project

1.  In case of your Web Browser fails to connect to Unity generated server:


![problem1](https://user-images.githubusercontent.com/1261195/180060675-18cd95b4-4cac-4d9a-bebc-58957a576579.png)
You can run a local server at the build directory manually.  For example,

php -S localhost:3000

or

python -m SimpleHTTPServer 3000

Then run the application from http://localhost:3000

2.  If you use AgoraTemplate while your Editor is version 2020/2021/2022, you will see a white page displaying no WebGL canvas. Use **AgoraTemplate2020** instead.

  
  

3.  If you see an error message about undefined _createRtcEngine, then you failed to provide a valid template for running WebGL, remember to select **AgoraTemplate** or **AgoraTemplate2020**:  
    ![problem2](https://user-images.githubusercontent.com/1261195/180060902-1f127c95-5073-4bd7-b536-c6b24bb47d33.png)
  

4.  On Unity 2020 or above, if the build doesn’t start on Chrome, you may see this JS Console log message:  

![zip issue](https://user-images.githubusercontent.com/1261195/180061060-28f0b854-3be5-4921-9606-f09dc98b661a.png)


Fix it by disabling the compression format in Publishing Settings.


![disable zip](https://user-images.githubusercontent.com/1261195/180061099-4617851d-b583-4d4b-a7c0-002a0949d477.png)

5.  Unity SDK 2021 (and some later versions): there is a new emscripten STRICT mode introduced, and it affects symbol checking, and also disables auto-includes of js libraries. Fix this problem by adding 
“-s ERROR_ON_UNDEFINED_SYMBOLS=0 “ to WebGLEmscriptenArgs: in  
    ProjectSettings\ProjectSettings.asset.

7.  Compilation error about “**UnityHook**” undefined: this could be due to an upgrade of the SDK affecting the cache in your project. Make sure you clean your Unity project completely and import the SDK again.

----------