## Einen neuen Feature Branch erstellen (Workflow)

1. Im Terminal den develop Branch auschecken.
```shell
$ git checkout develop
```

2. Den develop Branch auf den aktuellen Stand bringen.
```shell
$ git pull
```

3. Einen neuen lokalen Feature Branch anlegen.
```shell
$ git branch feature/xxx
```

4. In den Branch navigieren.
```shell
$ git checkout feature/xxx
```

5. An seinem Code arbeiten

6. Die Änderungen committen.
```shell
$ git add . && git commit -m "some message"
```

6. Die Änderungen auf den remote Branch pushen (erstellt automatisch einen remote feature Branch).
```shell
$ git push --set-upstream origin feature/xxx
```