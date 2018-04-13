# build

``` bash
build/product/build.sh

```

# adoc -> html

``` bash
build/docs/build.sh

```

# release

``` bash
# タグ作成、CHANGELOG.md生成
export GITHUB_TOKEN="${GITHUB_TOKEN}"
build/release/prepare.sh --dry-run
# まだconventional-changelogが使いこなせていないので、CHANGELOG.mdの内容を確認

# push
git push origin --tags
```
