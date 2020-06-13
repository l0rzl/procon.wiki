# memoranda
## これは備忘録かな

ただいまWiki操作練習中  
このページもね

***

## 折角なのでネタを１つ
### GitpodではRubyのdebugがうまく動かない件
*launch.json* の標準設定はこんな具合
```json
  {
    "name": "Debug Local File",
    "type": "Ruby",
    "request": "launch",
    "cwd": "${workspaceRoot}",
    "program": "${workspaceRoot}/main.rb",
    "useBundler": false
  },
```

それでdebugを開始するとエラーが出て動かない。  
※もちろんgemやVS Code Extensionsは導入済み
* ``"useBundler": true`` の場合  
> /home/gitpod/.rvm/gems/ruby-2.6.5/gems/bundler-2.1.4/lib/bundler/spec_set.rb:86:in `block in materialize': Could not find rake-13.0.1 in any of the sources (Bundler::GemNotFound)

* ``"useBundler": false`` の場合  
> /home/gitpod/.rvm/rubies/ruby-2.6.5/lib/ruby/site_ruby/2.6.0/rubygems.rb:284:in `find_spec_for_exe': can't find gem ruby-debug-ide (>= 0.a) with executable rdebug-ide (Gem::GemNotFoundException)
  

エラーを解決するには *launch.json* (※上述の構文) にこれを1行追加しよう。  
``   "env": {"GEM_HOME":"/workspace/.rvm"}, ``

たったこれだけのために半日無駄にしたよ。

