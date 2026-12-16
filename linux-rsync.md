# rsyncによるディレクトリの同期

```sh
rsync -avqI --no-times --delay-updates --delete-delay --exclude-from=rsync.ignore my_app /var/www/
```
