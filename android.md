# Build
meteor build ~/build-output-directory --server=http://ps-volleyball.herokuapp.com/

# sign
keytool -genkey -alias psvolleyball -keyalg RSA -keysize 2048 -validity 10000

cd ~/build-output-directory/android/ && jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 release-.apk your-app-name

$ANDROID_HOME/build-tools/23.0.1/zipalign 4 release-.apk production.apk