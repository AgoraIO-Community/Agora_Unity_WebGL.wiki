# Supported Features
* Video Chat
* Voice Chat
* ScreenSharing
* MultiChannel
* AudioVolumeIndication
* DeviceManager
* AudioMixing
* PushVideoFrame
* Sound Effects
* DataStream
* Transcoding
* AudioRecording
* MediaRelay
* Watermark
* Virtual Background


For more information, please see Appendix A - Supported APIs
## Work in Progress
- Spatial Audio

## Upcoming features:
- RTM SDK (Separate Repo)

## Unsupported features:

-   AudioRawDataManager
-   VideoRawDataManager
-   MetaDataObserver
-   PacketObserver
-   PushAudioFrame

# ## 


<h1 class="c2" id="h.p2zvmji09y31" style="padding-top: 20pt; color: rgb(0, 0, 0); font-size: 20pt; padding-bottom: 6pt; font-family: Arial; line-height: 1.15; break-after: avoid; orphans: 2; widows: 2; text-align: left; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; text-indent: 0px; text-transform: none; white-space: normal; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="c24" style="color: rgb(0, 0, 0); font-weight: 400; text-decoration: none; vertical-align: baseline; font-size: 20pt; font-family: Arial; font-style: normal;">Appendix A - Supported APIs</span></h1><p class="c4" style="margin: 0px; color: rgb(0, 0, 0); font-size: 11pt; font-family: Arial; padding-top: 0pt; padding-bottom: 0pt; line-height: 1.15; orphans: 2; widows: 2; text-align: left; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; text-indent: 0px; text-transform: none; white-space: normal; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="c6" style="color: rgb(0, 0, 0); font-weight: 400; text-decoration: none; vertical-align: baseline; font-size: 11pt; font-family: Arial; font-style: normal;">If an API is not listed here, then it is probably not supported.</span></p><p class="c4 c8" style="margin: 0px; color: rgb(0, 0, 0); font-size: 11pt; font-family: Arial; padding-top: 0pt; padding-bottom: 0pt; line-height: 1.15; orphans: 2; widows: 2; text-align: left; height: 11pt; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; text-indent: 0px; text-transform: none; white-space: normal; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="c6" style="color: rgb(0, 0, 0); font-weight: 400; text-decoration: none; vertical-align: baseline; font-size: 11pt; font-family: Arial; font-style: normal;"></span></p><a id="t.4814d726bda6cc558a90c3a8be378416b4097be3" style="color: rgb(0, 0, 0); font-family: Roboto, arial, sans, sans-serif; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"></a><a id="t.0" style="color: rgb(0, 0, 0); font-family: Roboto, arial, sans, sans-serif; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"></a>

Class | C# Method
-- | --
AgoraChannel | bool CreateEngine(string appId);
AgoraChannel | CONNECTION_STATE_TYPE GetConnectionState()
AgoraChannel | int AddPublishStreamUrl(string url, bool transcodingEnabled)
AgoraChannel | int AddPublishStreamUrl(string url, bool transcodingEnabled);
AgoraChannel | int AdjustUserPlaybackSignalVolume(uint userId, int volume)
AgoraChannel | int CreateDataStream(bool reliable, bool ordered)
AgoraChannel | int DisableAudio();
AgoraChannel | int DisableLastmileTest();
AgoraChannel | int DisableVideo();
AgoraChannel | int EnableAudio();
AgoraChannel | int EnableAudioVolumeIndication(int interval, int smooth, bool report_vad);
AgoraChannel | int EnableEncryption(bool enabled, EncryptionConfig encryptionConfig)
AgoraChannel | int EnableLastmileTest();
AgoraChannel | int EnableLocalAudio(bool enabled);
AgoraChannel | int EnableLocalVideo(bool enabled);
AgoraChannel | int EnableVideo();
AgoraChannel | int EnableVideoObserver();
AgoraChannel | int GetConnectionState();
AgoraChannel | int JoinChannel(string channelName, string info = "", uint uid = 0)
AgoraChannel | int JoinChannel(string token, string info, uint uid, ChannelMediaOptions channelMediaOptions)
  |  
AgoraChannel | int LeaveChannel();
  |  
AgoraChannel | int MuteAllRemoteAudioStreams(bool mute);
  |  
AgoraChannel | int MuteAllRemoteVideoStreams(bool mute);
AgoraChannel | int MuteLocalAudioStream(bool mute);
AgoraChannel | int MuteLocalVideoStream(bool mute);
AgoraChannel | int MuteRemoteAudioStream(uint userId, bool mute)
AgoraChannel | int MuteRemoteVideoStream(uint userId, bool mute)
AgoraChannel | int Publish()
AgoraChannel | int RenewToken(string token);
AgoraChannel | int SetAudioProfile(AUDIO_PROFILE_TYPE audioProfile, AUDIO_SCENARIO_TYPE scenario)
AgoraChannel | int SetChannelProfile(CHANNEL_PROFILE profile)
AgoraChannel | int SetClientRole(CLIENT_ROLE_TYPE role, ClientRoleOptions audienceLatencyLevel)
AgoraChannel | int SetClientRole(CLIENT_ROLE_TYPE role)
AgoraChannel | int SetLiveTranscoding(LiveTranscoding transcoding)
AgoraChannel | int SetLogFilter(uint filter);
AgoraChannel | int SetRemoteDefaultVideoStreamType(REMOTE_VIDEO_STREAM_TYPE streamType)
AgoraChannel | int SetRemoteVideoStreamType(uint uid,int streamType);
AgoraChannel | int SetRemoteVideoStreamType(uint userId, REMOTE_VIDEO_STREAM_TYPE streamType)
AgoraChannel | int SetVideoEncoderConfiguration(VideoEncoderConfiguration configuration)
AgoraChannel | int StartAudioMixing(string filePath, bool loopBack, bool replace,int cycle);
AgoraChannel | int StartChannelMediaRelay(ChannelMediaRelayConfiguration channelMediaRelayConfiguration)
AgoraChannel | int StartPreview()
AgoraChannel | int StopAudioMixing();
AgoraChannel | int StopChannelMediaRelay()
AgoraChannel | int StopPreview()
AgoraChannel | int SwitchCamera();
AgoraChannel | int Unpublish()
AgoraChannel | int UpdateChannelMediaRelay(ChannelMediaRelayConfiguration channelMediaRelayConfiguration)
AgoraChannel | string ChannelId()
AudioEffectManagerImpl | int GetEffectsVolume();
AudioEffectManagerImpl | int PauseAllEffects();
AudioEffectManagerImpl | int PauseEffect(int soundId);
AudioEffectManagerImpl | int PlayEffect(int soundId, string filePath,int loopCount, double pitch, double pan,int gain, bool publish);
AudioEffectManagerImpl | int PreloadEffect(int soundId, string filePath);
AudioEffectManagerImpl | int ResumeEffect(int soundId);
AudioEffectManagerImpl | int SetEffectsVolume(int volume);
AudioEffectManagerImpl | int StopAllEffects();
AudioEffectManagerImpl | int StopEffect(int soundId);
AudioPlaybackDeviceManager | bool IsAudioPlaybackDeviceMute();
AudioPlaybackDeviceManager | int GetAudioPlaybackDevice(int index, IntPtr deviceName, IntPtr deviceId);
AudioPlaybackDeviceManager | int GetAudioPlaybackDeviceVolume();
AudioPlaybackDeviceManager | int SetAudioPlaybackDevice(string deviceId);
AudioPlaybackDeviceManager | int SetAudioPlaybackDeviceMute(bool mute);
AudioRecordingDeviceManager | bool IsAudioRecordingDeviceMute();
AudioRecordingDeviceManager | int GetAudioRecordingDevice(int index, IntPtr deviceName,IntPtr deviceId);
AudioRecordingDeviceManager | int GetAudioRecordingDeviceCount();
AudioRecordingDeviceManager | int GetAudioRecordingDeviceVolume();
AudioRecordingDeviceManager | int GetCurrentRecordingDevice(IntPtr deviceId);
AudioRecordingDeviceManager | int GetCurrentRecordingDeviceInfo(IntPtr deviceName, IntPtr deviceId);
AudioRecordingDeviceManager | int SetAudioRecordingDevice(string deviceId);
AudioRecordingDeviceManager | int SetAudioRecordingDeviceMute(bool mute);
IRtcEngine | AddVideoWatermark(RtcImage rtcImage)
IRtcEngine | AddVideoWatermark(string watermarkUrl, WatermarkOptions watermarkOptions)
IRtcEngine | int AdjustAudioMixingPlayoutVolume(int volume);
IRtcEngine | int AdjustAudioMixingPublishVolume(int volume);
IRtcEngine | int AdjustAudioMixingVolume(int volume);
IRtcEngine | int AdjustPlaybackSignalVolume(int volume);
IRtcEngine | int AdjustRecordingSignalVolume(int volume);
IRtcEngine | int AdjustUserPlaybackSignalVolume(uint uid, int volume);
IRtcEngine | int ClearVideoWatermarks();
IRtcEngine | int DisableVideoObserver();
IRtcEngine | int EnableDualStreamMode(bool enabled);
  |  
IRtcEngine | int GetAudioMixingCurrentPosition();
IRtcEngine | int GetAudioMixingDuration();
IRtcEngine | int GetAudioMixingPlayoutVolume();
IRtcEngine | int GetAudioMixingPublishVolume();
IRtcEngine | int MuteRemoteAudioStream(uint uid, bool mute);
IRtcEngine | int MuteRemoteVideoStream(uint uid, bool mute);
IRtcEngine | int PauseAudioMixing();
IRtcEngine | int RemovePublishStreamUrl(string url);
IRtcEngine | int SetAudioMixingPitch(int pitch);
IRtcEngine | int SetAudioMixingPosition(int pos)
IRtcEngine | int SetAudioMixingPosition(int pos);
IRtcEngine | int SetCameraCapturerConfiguration(CameraCapturerConfiguration cameraCaptureConfiguration)
IRtcEngine | int SetDefaultMuteAllRemoteAudioStreams(bool mute);
IRtcEngine | int SetDefaultMuteAllRemoteVideoStreams(bool mute);
IRtcEngine | int SetLocalPublishFallbackOption(STREAM_FALLBACK_OPTIONS option)
IRtcEngine | int SetMirrorApplied(bool wheatherApply)
IRtcEngine | int SetMixedAudioFrameParameters(int sampleRate, int samplesPerCall)
IRtcEngine | int SetMultiChannelWant(bool multiChannelWant)
IRtcEngine | int SetMultiChannelWant(bool multiChannelWant)
IRtcEngine | int SetParameters(string parameters)
IRtcEngine | int SetPlaybackDeviceVolume(int volume);
IRtcEngine | int SetRemoteDefaultVideoStreamType(REMOTE_VIDEO_STREAM_TYPE remoteVideoStreamType)
IRtcEngine | int SetRemoteSubscribeFallbackOption(STREAM_FALLBACK_OPTIONS option)
IRtcEngine | int SetRemoteUserPriority(uint uid, PRIORITY_TYPE userPriority)
IRtcEngine | int SetVoiceOnlyMode (bool enable)
IRtcEngine | int StartAudioRecording(string filePath,int quality);
IRtcEngine | int StartChannelMediaRelay(ChannelMediaRelayConfiguration mediaRelayConfiguration)
IRtcEngine | int StopAudioRecording();
IRtcEngine | int StopChannelMediaRelay();
IRtcEngine | Int StartScreenCaptureForWeb(bool loopbackEnabled)Int StartNewScreenCaptureForWeb(uint uid, bool loopbackEnabled)int StopScreenCapture();int SwitchChannel()
VideoDeviceManager | bool CreateAVideoDeviceManager();
VideoDeviceManager | bool ReleaseAVideoDeviceManager();
VideoDeviceManager | int GetCurrentVideoDevice(IntPtr deviceId);
VideoDeviceManager | int GetVideoDevice (int index, ref string deviceName, ref string deviceId)
VideoDeviceManager | int GetVideoDeviceCount();
VideoDeviceManager | int SetVideoDevice (string deviceId)
VideoRawDataManager | int RegisterVideoRawDataObserver()
VideoRawDataManager | int SetOnCaptureVideoFrameCallback(OnCaptureVideoFrameHandler action)

<p class="c4 c8" style="margin: 0px; color: rgb(0, 0, 0); font-size: 11pt; font-family: Arial; padding-top: 0pt; padding-bottom: 0pt; line-height: 1.15; orphans: 2; widows: 2; text-align: left; height: 11pt; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; text-indent: 0px; text-transform: none; white-space: normal; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="c6" style="color: rgb(0, 0, 0); font-weight: 400; text-decoration: none; vertical-align: baseline; font-size: 11pt; font-family: Arial; font-style: normal;"></span></p><br class="Apple-interchange-newline">