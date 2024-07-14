Welcome to the pcm wiki!

# compile all the stuff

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

````

```vss``` is a script to run msvc x64 env, no more to tell

# In some other random linux box like a rhel8

````
git clone --recursive https://github.com/alastorid/pcm.git
cd pcm/scripts/grafana
sed -i 's/docker/podman/g' start.sh
./start.sh http://1.1.1.1:19738
````

