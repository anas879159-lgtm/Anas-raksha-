# ANAS RAKSHA - Made by Anas
# Ye file GitHub pe ".github/workflows/build.yml" naam se rakho.
# GitHub apne aap Android app (APK) bana dega - bilkul free.
name: Build ANAS RAKSHA APK

on:
  push:
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: App ka code banao
        run: |
          set -e
          mkdir -p raksha
          cat > "raksha/settings.gradle" <<'RAKSHA_EOF'
          pluginManagement {
              repositories { google(); mavenCentral(); gradlePluginPortal() }
          }
          dependencyResolutionManagement {
              repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
              repositories { google(); mavenCentral() }
          }
          rootProject.name = "AnasRaksha"
          include ':app'
          RAKSHA_EOF
          cat > "raksha/build.gradle" <<'RAKSHA_EOF'
          plugins {
              id 'com.android.application' version '8.5.2' apply false
          }
          RAKSHA_EOF
          cat > "raksha/gradle.properties" <<'RAKSHA_EOF'
          org.gradle.jvmargs=-Xmx2048m
          android.useAndroidX=true
          RAKSHA_EOF
          mkdir -p "raksha/app"
          cat > "raksha/app/build.gradle" <<'RAKSHA_EOF'
          plugins {
              id 'com.android.application'
          }

          android {
              namespace 'com.anas.raksha'
              compileSdk 34

              defaultConfig {
                  applicationId "com.anas.raksha"
                  minSdk 24
                  targetSdk 34
                  versionCode 1
                  versionName "1.0"
              }

              buildTypes {
                  release { minifyEnabled false }
              }

              compileOptions {
                  sourceCompatibility JavaVersion.VERSION_17
                  targetCompatibility JavaVersion.VERSION_17
              }
          }
          RAKSHA_EOF
          mkdir -p "raksha/app/src/main"
          cat > "raksha/app/src/main/AndroidManifest.xml" <<'RAKSHA_EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">

              <uses-permission android:name="android.permission.SEND_SMS" />
              <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
              <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
              <uses-permission android:name="android.permission.CALL_PHONE" />
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE_LOCATION" />
              <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
              <uses-permission android:name="android.permission.VIBRATE" />
              <uses-permission android:name="android.permission.WAKE_LOCK" />

              <uses-feature android:name="android.hardware.telephony" android:required="false" />
              <uses-feature android:name="android.hardware.camera.flash" android:required="false" />

              <application
                  android:allowBackup="true"
                  android:icon="@drawable/ic_launcher"
                  android:roundIcon="@drawable/ic_launcher"
                  android:label="@string/app_name"
                  android:theme="@style/AppTheme">

                  <activity
                      android:name=".MainActivity"
                      android:exported="true"
                      android:screenOrientation="portrait">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>

                  <activity
                      android:name=".FakeCallActivity"
                      android:exported="false"
                      android:screenOrientation="portrait"
                      android:showWhenLocked="true"
                      android:turnScreenOn="true" />

                  <service
                      android:name=".RakshaService"
                      android:exported="false"
                      android:foregroundServiceType="location" />
              </application>
          </manifest>
          RAKSHA_EOF
          mkdir -p "raksha/app/src/main/java/com/anas/raksha"
          cat > "raksha/app/src/main/java/com/anas/raksha/Prefs.java" <<'RAKSHA_EOF'
          package com.anas.raksha;

          import android.content.Context;
          import android.content.SharedPreferences;

          import java.util.ArrayList;
          import java.util.List;

          final class Prefs {
              static final String NAME = "name";
              static final String PHONE = "phone";
              static final String AUTOCALL = "autocall";
              static final String GUARD = "guard";
              static final String SOS_ACTIVE = "sos_active";
              static final String FAKE_NAME = "fake_name";

              private Prefs() {}

              static SharedPreferences get(Context c) {
                  return c.getSharedPreferences("anas_raksha", Context.MODE_PRIVATE);
              }

              static List<String> phones(Context c) {
                  SharedPreferences p = get(c);
                  List<String> out = new ArrayList<>();
                  for (int i = 0; i < 5; i++) {
                      String n = p.getString(PHONE + i, "").replace(" ", "").trim();
                      if (!n.isEmpty()) out.add(n);
                  }
                  return out;
              }

              static String name(Context c) {
                  return get(c).getString(NAME, "").trim();
              }
          }
          RAKSHA_EOF
          mkdir -p "raksha/app/src/main/java/com/anas/raksha"
          cat > "raksha/app/src/main/java/com/anas/raksha/Util.java" <<'RAKSHA_EOF'
          package com.anas.raksha;

          import android.Manifest;
          import android.content.Context;
          import android.content.pm.PackageManager;
          import android.os.Build;
          import android.os.VibrationEffect;
          import android.os.Vibrator;
          import android.telephony.SmsManager;

          import java.util.ArrayList;

          final class Util {
              private Util() {}

              /** Sabhi trusted contacts ko SMS bhejta hai. Kitno ko gaya, wo return karta hai. */
              static int sendSms(Context c, String msg) {
                  if (c.checkSelfPermission(Manifest.permission.SEND_SMS) != PackageManager.PERMISSION_GRANTED) return 0;
                  SmsManager sm;
                  try {
                      if (Build.VERSION.SDK_INT >= 31) sm = c.getSystemService(SmsManager.class);
                      else sm = SmsManager.getDefault();
                  } catch (Exception e) {
                      return 0;
                  }
                  if (sm == null) return 0;
                  int ok = 0;
                  for (String num : Prefs.phones(c)) {
                      try {
                          ArrayList<String> parts = sm.divideMessage(msg);
                          if (parts.size() > 1) sm.sendMultipartTextMessage(num, null, parts, null, null);
                          else sm.sendTextMessage(num, null, msg, null, null);
                          ok++;
                      } catch (Exception ignored) {
                      }
                  }
                  return ok;
              }

              static void vibrate(Context c, long[] pattern, int repeat) {
                  try {
                      Vibrator v = (Vibrator) c.getSystemService(Context.VIBRATOR_SERVICE);
                      if (v == null || !v.hasVibrator()) return;
                      if (Build.VERSION.SDK_INT >= 26) v.vibrate(VibrationEffect.createWaveform(pattern, repeat));
                      else v.vibrate(pattern, repeat);
                  } catch (Exception ignored) {
                  }
              }

              static void stopVibrate(Context c) {
                  try {
                      Vibrator v = (Vibrator) c.getSystemService(Context.VIBRATOR_SERVICE);
                      if (v != null) v.cancel();
                  } catch (Exception ignored) {
                  }
              }
          }
          RAKSHA_EOF
          mkdir -p "raksha/app/src/main/java/com/anas/raksha"
          cat > "raksha/app/src/main/java/com/anas/raksha/Siren.java" <<'RAKSHA_EOF'
          package com.anas.raksha;

          import android.media.AudioFormat;
          import android.media.AudioManager;
          import android.media.AudioTrack;

          /** Tez police-jaisi siren aawaz banata hai (koi sound file nahi chahiye). */
          final class Siren {
              private volatile boolean running = false;

              void start() {
                  if (running) return;
                  running = true;
                  new Thread(() -> {
                      int sr = 22050;
                      int min = AudioTrack.getMinBufferSize(sr, AudioFormat.CHANNEL_OUT_MONO, AudioFormat.ENCODING_PCM_16BIT);
                      AudioTrack at;
                      try {
                          at = new AudioTrack(AudioManager.STREAM_MUSIC, sr, AudioFormat.CHANNEL_OUT_MONO,
                                  AudioFormat.ENCODING_PCM_16BIT, Math.max(min, 4096), AudioTrack.MODE_STREAM);
                          at.play();
                      } catch (Exception e) {
                          running = false;
                          return;
                      }
                      short[] buf = new short[1024];
                      double phase = 0, t = 0;
                      while (running) {
                          for (int i = 0; i < buf.length; i++) {
                              double f = 1150 + 550 * Math.sin(2 * Math.PI * t * 1.3);
                              phase += 2 * Math.PI * f / sr;
                              if (phase > 2 * Math.PI) phase -= 2 * Math.PI;
                              buf[i] = (short) (Math.sin(phase) > 0 ? 30000 : -30000);
                              t += 1.0 / sr;
                          }
                          at.write(buf, 0, buf.length);
                      }
                      try { at.stop(); } catch (Exception ignored) {}
                      at.release();
                  }).start();
              }

              void stop() {
                  running = false;
              }
          }
          RAKSHA_EOF
          mkdir -p "raksha/app/src/main/java/com/anas/raksha"
          cat > "raksha/app/src/main/java/com/anas/raksha/RakshaService.java" <<'RAKSHA_EOF'
          package com.anas.raksha;

          import android.Manifest;
          import android.app.Notification;
          import android.app.NotificationChannel;
          import android.app.NotificationManager;
          import android.app.PendingIntent;
          import android.app.Service;
          import android.content.BroadcastReceiver;
          import android.content.Context;
          import android.content.Intent;
          import android.content.IntentFilter;
          import android.content.pm.PackageManager;
          import android.content.pm.ServiceInfo;
          import android.hardware.Sensor;
          import android.hardware.SensorEvent;
          import android.hardware.SensorEventListener;
          import android.hardware.SensorManager;
          import android.location.Location;
          import android.location.LocationListener;
          import android.location.LocationManager;
          import android.os.Build;
          import android.os.Bundle;
          import android.os.Handler;
          import android.os.IBinder;
          import android.os.Looper;
          import android.os.PowerManager;
          import android.os.SystemClock;

          import java.util.ArrayList;
          import java.util.List;
          import java.util.Locale;

          /**
           * ANAS RAKSHA ka dil: SOS SMS + location updates + Guard mode
           * (power button 4 baar / phone hilana = SOS).
           */
          public class RakshaService extends Service implements SensorEventListener, LocationListener {

              static final String A_GUARD_ON = "com.anas.raksha.GUARD_ON";
              static final String A_GUARD_OFF = "com.anas.raksha.GUARD_OFF";
              static final String A_SOS = "com.anas.raksha.SOS";
              static final String A_SAFE = "com.anas.raksha.SAFE";
              static final String A_CANCEL = "com.anas.raksha.CANCEL";
              static final String ACTION_STATUS = "com.anas.raksha.STATUS";

              private static final String CH = "anas_raksha_alerts";
              private static final int NOTIF_ID = 7;
              private static final long UPDATE_EVERY = 2 * 60 * 1000L;   // har 2 minute
              private static final int MAX_UPDATES = 15;                 // 30 minute tak
              private static final long GRACE_MS = 6000;                 // auto-trigger cancel karne ka time

              private Handler h;
              private LocationManager lm;
              private SensorManager sm;
              private Location best;
              private boolean guard, sos, pending, firstSent, locListening, triggersOn;
              private int updates;
              private String reason = "SOS";
              private String statusLine = "";
              private long lastShake;
              private final List<Long> shakes = new ArrayList<>();
              private final List<Long> presses = new ArrayList<>();
              private PowerManager.WakeLock wl;

              private final BroadcastReceiver screenRx = new BroadcastReceiver() {
                  @Override
                  public void onReceive(Context c, Intent i) {
                      long now = SystemClock.elapsedRealtime();
                      presses.add(now);
                      while (!presses.isEmpty() && now - presses.get(0) > 4000) presses.remove(0);
                      if (presses.size() >= 4) {
                          presses.clear();
                          autoTrigger("Power button baar-baar dabaya");
                      }
                  }
              };

              private final Runnable firstSend = this::sendFirst;

              private final Runnable pendingFire = () -> {
                  pending = false;
                  startSos(reason);
              };

              private final Runnable periodic = new Runnable() {
                  @Override
                  public void run() {
                      if (!sos) return;
                      updates++;
                      String n = Prefs.name(RakshaService.this);
                      String who = n.isEmpty() ? "Meri" : n + " ki";
                      Util.sendSms(RakshaService.this, "SOS update " + updates + ": " + who + " nayi location\n" + loc() + "\n-ANAS RAKSHA");
                      statusLine = "Update " + updates + "/" + MAX_UPDATES + " bheja";
                      updateNotif();
                      if (updates < MAX_UPDATES) h.postDelayed(this, UPDATE_EVERY);
                      else stopLocation();
                  }
              };

              @Override
              public void onCreate() {
                  super.onCreate();
                  h = new Handler(Looper.getMainLooper());
                  lm = (LocationManager) getSystemService(LOCATION_SERVICE);
                  sm = (SensorManager) getSystemService(SENSOR_SERVICE);
                  if (Build.VERSION.SDK_INT >= 26) {
                      NotificationChannel ch = new NotificationChannel(CH, "ANAS RAKSHA", NotificationManager.IMPORTANCE_HIGH);
                      ch.setDescription("SOS aur Guard mode");
                      NotificationManager nm = (NotificationManager) getSystemService(NOTIFICATION_SERVICE);
                      if (nm != null) nm.createNotificationChannel(ch);
                  }
                  guard = Prefs.get(this).getBoolean(Prefs.GUARD, false);
                  if (guard) enableTriggers();
              }

              @Override
              public int onStartCommand(Intent intent, int flags, int startId) {
                  if (!goForeground()) {
                      stopSelf();
                      return START_NOT_STICKY;
                  }
                  String a = intent != null ? intent.getAction() : null;
                  if (a != null) {
                      switch (a) {
                          case A_GUARD_ON:
                              guard = true;
                              enableTriggers();
                              break;
                          case A_GUARD_OFF:
                              guard = false;
                              disableTriggers();
                              break;
                          case A_SOS:
                              String r = intent.getStringExtra("reason");
                              cancelPending();
                              startSos(r != null ? r : "SOS button dabaya");
                              break;
                          case A_SAFE:
                              cancelPending();
                              stopSos(true);
                              break;
                          case A_CANCEL:
                              cancelPending();
                              break;
                          default:
                              break;
                      }
                  }
                  persist();
                  updateNotif();
                  broadcast();
                  if (!guard && !sos && !pending) {
                      stopForeground(STOP_FOREGROUND_REMOVE);
                      stopSelf();
                      return START_NOT_STICKY;
                  }
                  return START_STICKY;
              }

              // ---------------- SOS ----------------

              private void startSos(String r) {
                  if (sos) return;
                  sos = true;
                  reason = r;
                  updates = 0;
                  firstSent = false;
                  statusLine = "Location dhoondh rahe hain...";
                  persist();
                  Util.vibrate(this, new long[]{0, 500, 200, 500, 200, 500}, -1);
                  acquireWakeLock();
                  best = lastKnown();
                  startLocation();
                  if (best != null && System.currentTimeMillis() - best.getTime() < 60_000) sendFirst();
                  else h.postDelayed(firstSend, 15_000);
                  updateNotif();
                  broadcast();
              }

              private void sendFirst() {
                  if (!sos || firstSent) return;
                  firstSent = true;
                  h.removeCallbacks(firstSend);
                  String n = Prefs.name(this);
                  String who = n.isEmpty() ? "Mujhe" : n + " ko";
                  String msg = "SOS! " + who + " turant madad chahiye!\n" + reason + "\n" + loc() + "\n-ANAS RAKSHA";
                  int sent = Util.sendSms(this, msg);
                  statusLine = sent > 0 ? sent + " contacts ko SMS gaya. Har 2 min update." : "SMS nahi gaya! 112 call karo.";
                  h.postDelayed(periodic, UPDATE_EVERY);
                  updateNotif();
                  broadcast();
              }

              private void stopSos(boolean sendSafe) {
                  if (!sos) return;
                  sos = false;
                  h.removeCallbacks(firstSend);
                  h.removeCallbacks(periodic);
                  stopLocation();
                  if (sendSafe) {
                      String n = P
