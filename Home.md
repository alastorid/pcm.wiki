Welcome to the pcm wiki!

# Use it on Windows
## On Windows
````
rmdir /s /q pcm
git clone --recursive https://github.com/alastorid/pcm.git
pushd pcm
call vcc
mkdir build
pushd build
cmake .. -A x64
cmake --build . --config Release --parallel
popd
pushd src\WinMSRDriver
MSBuild.exe MSR.vcxproj -property:Configuration=Release -property:Platform=x64
popd
popd


:: Run the pcm-sensor-server.exe on some Windows machine which turned Intel PCM on.
:: If you got some socket error, run the following line and retry
:: mklink /J C:\Windows\^%SystemRoot^% C:\Windows
````

```vss``` is a script to run msvc x64 env, no more to tell

# In some other random linux box

````
git clone --recursive https://github.com/alastorid/pcm.git
cd pcm/scripts/grafana
sed -i 's/docker/podman/g' start.sh
./start.sh http://1.1.1.1:9738
````
`1.1.1.1` is the windows box running pcm-sensor-server.exe

