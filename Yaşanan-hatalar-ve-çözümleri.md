## 1- `No source of timezone data could be found.` hatası **windows 10**

Websitesini Windows 10'da lokalde çalıştırmaya çalıştığımda 'bundle install' ve 'bundle exec jekyll serve -w' komutları yeterli olmuyor.

```
Configuration file: C:/Users/menes/Desktop/Summer 2020/missing-semester-tr.github.io/_config.yml
jekyll 3.8.5 | Error:  No source of timezone data could be found.
Please refer to http://tzinfo.github.io/datasourcenotfound for help resolving this error.
```

hatası alıyorum.

### Çözüm:
Tzinfo-data gem'i yüklenince ve Gemfile'a gem 'tzinfo-data' eklenince çözülüyor.

https://github.com/missing-semester-tr/missing-semester-tr.github.io/issues/44
