Welcome to the weex_native wiki!
```bash
#!/bin/sh
if [ $# -ne 1 ]; then
    echo "need to pass argument, v8 or jsc" 1>&2
    exit 1
fi

case $1 in
    v8) JS_BRANCH=v8upgrade_google ;;
    jsc) JS_BRANCH=JSC ;;
    *)	echo "unknown argument $1" 1>&2; exit 1; ;;
esac

mkdir weex
cd weex
rm lib*.so
git clone https://github.com/linzj/weex_native.git jsengine
cd jsengine
git checkout $JS_BRANCH

if [ $JS_BRANCH = "JSC" ]; then
    ./build.jsc.sh
    mv lib*.so ../
else
    ./build.sh
    mv aliout/armeabi-v7a/libweexv8.so ../libweexjsc.so
fi

cd ..
mkdir weex_java
rsync -a jsengine/.git/ weex_java/.git/
cd weex_java
git checkout -f google
git checkout .
mkdir -p android/sdk/libs/armeabi/
rm android/sdk/libs/armeabi/*
cp ../lib*.so android/sdk/libs/armeabi/
cd android/playground
./gradlew build -x lint -x test -x license -x testDebugUnitTest -x testReleaseUnitTest -x lintVitalRelease && adb install -r ./app/build/outputs/apk/playground.apk

```