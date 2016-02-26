# Build
`meteor build ~/build-output-directory --server=http://ps-volleyball.herokuapp.com/`

# sign

`cd ~/build-output-directory/android/ && jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 release-unsigned.apk psvolleyball`

`$ANDROID_HOME/build-tools/23.0.1/zipalign 4 release-unsigned.apk production.apk`