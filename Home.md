# build

``` bash
cd build
./build-product.sh

```

# 動作確認

``` bash
#--------------------------------------------------
# install
#--------------------------------------------------
cd dist/
tar xzf ./in-house-swagger-with-depends-*.tar.gz
cd ./in-house-swagger-with-depends-*/bin/
./install


#--------------------------------------------------
# generate
#--------------------------------------------------
# 引数なし→codegen-cli langs
./generate

#swagger-codegen-cli で提供されているデフォルトlanguageでリソースを生成する場合:
./generate \
  generate \
  -i http://petstore.swagger.io/v2/swagger.json \
  -l typescript-angular \
  -o ../output/typescript-angular
echo $?
ls -l ../output/typescript-angular

#デフォルトlanguage + カスタムtemplate でリソースを生成する場合:
./generate \
  generate \
  -i http://petstore.swagger.io/v2/swagger.json \
  -l typescript-angular2 \
  -t ../config/templates/_default/typescript-angular2 \
  -o ../output/typescript-angular2
echo $?
ls -l ../output/typescript-angular2

# カスタムlanguage(jar) でリソースを生成する場合:
./generate \
  -cl CustomLanguageName \
  -i http://petstore.swagger.io/v2/swagger.json \
  -o ../output/CustomLanguageName
echo $?
ls -l ../output/CustomLanguageName

# カスタムlanguage(goovy) でリソースを生成する場合:
./generate \
  -cl CustomLanguageNameGroovy \
  -i http://petstore.swagger.io/v2/swagger.json \
  -o ../output/CustomLanguageNameGroovy
echo $?
ls -l ../output/CustomLanguageNameGroovy


#--------------------------------------------------
# server
#--------------------------------------------------
# 起動
./server start
curl localhost:8081 > /dev/null
echo $?

# 重複起動
./server start
echo $?

curl localhost:8081 > /dev/null
echo $?

# restart
./server restart
curl localhost:8081 > /dev/null
echo $?

# 停止
./server stop
curl localhost:8081 > /dev/null
echo $?

# 停止済み
./server stop
echo $?

# 停止状態からのrestart
./server restart
echo $?

curl localhost:8081 > /dev/null
echo $?

# 終了
./server stop

```