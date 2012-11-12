export PY_HOME=/mnt/jenkins/languages/python/r2.7/bin
export PY_HOME=/usr/bin
export PYTHONUSERBASE=$WORKSPACE
echo `pwd`
echo $WORKSPACE
ls -l `pwd`
ls -l $WORKSPACE
wget https://psutil.googlecode.com/files/psutil-0.6.1.tar.gz
tar -xf psutil-0.6.1.tar.gz
cd psutil-0.6.1
$PY_HOME/python setup.py build
cd build/lib.linux-x86_64-2.6
mv *.so psutil
cd ../../../
#git clone git@github.com:mongodb/mongo-orchestration.git --branch dev --depth 1 
git clone git@github.com:mongodb/mongo-orchestration.git --branch jenkins-test --depth 1 
cp -R psutil-0.6.1/build/lib.linux-x86_64-2.6/psutil mongo-orchestration/
cd mongo-orchestration
#git checkout jenkins
$PY_HOME/python27 --version
$PY_HOME/python27 server.py start -e "stable-release"
curl -i -H "Accept: application/json" -X POST -d "{\"name\": \"mongod\", \"params\": {\"port\": 27017, \"dbpath\": \"/tmp/dbpath\", \"logpath\":\"$PWD/mongo.log\"}}" http://127.0.0.1:8889/hosts
curl -i -H "Accept: application/json" -X GET http://localhost:8889/hosts