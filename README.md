# alpine-noctalia
## Зачем это всё надо
В репозиториях alpine отсутствует noctalia shell (архив, уже появилась) и композитор umbriel, поэтому я решил занятся исправлением ситуации, в этом репо вы найдете как готовые [.apk пакеты](https://github.com/remboplay7/alpine-hyprland-noctalia/tree/main/x86_64), так и APKBUILD файлы которые вы можете сами сбилдить.
## Для казуалов
Подключаем репозиторий дабы просто установить то что получилось сбилдить у меня.

Первой строкой в файле `/etc/apk/repositories` вставляем `https://raw.githubusercontent.com/remboplay7/alpine-noctalia/main`  (либо клонируем гит репо себе и подключаем как локальный репозиторий)

Чтобы репозиторий стал доверенным, добавьте публичный ключ подписи из этого репозитория в `/etc/apk/keys` (файл `alpine-6abcf56e.rsa.pub` лежит в корне репозитория):

```
doas wget -O /etc/apk/keys/alpine-6abcf56e.rsa.pub https://raw.githubusercontent.com/remboplay7/alpine-noctalia/main/alpine-6abcf56e.rsa.pub
```
или, если нет `wget`:
```
curl -fsSL https://raw.githubusercontent.com/remboplay7/alpine-noctalia/main/alpine-6abcf56e.rsa.pub | doas tee /etc/apk/keys/alpine-6abcf56e.rsa.pub >/dev/null
```

Обновляем индекс: `doas apk update`. Флаг `--allow-untrusted` больше не нужен — индекс и пакеты подписаны, а ключ установлен.

Проверяем пакеты `apk policy <интересующий_пакет>`, вы должны увидеть строчки вроде:
```
doas apk policy noctalia
noctalia policy:
  5.8.0-r0:
    lib/apk/db/installed
```
Можно приступать к установке `doas apk add noctalia` для noctalia.
И `doas apk add umbriel` для umbriel соответственно.

Дальнейший запуск и пользование не отличаются от любых других дистрибутивов с OpenRC.
## Для ноулайферов
Подготавливаем окружение.

`doas apk add alpine-sdk abuild apk-tools`

`doas adduser $USER abuild`

Что бы применить изменения в этой сессии (или просто перезагрузите пк):

`newgrp abuild`

abuild нужна пара RSA ключей, генерируем:

`abuild-keygen -a -i`

Там еще компиляторы нужны, линкеры, ninja, meson, make и прочая шняга, но я думаю разберётесь.
### Непосредственно сборка

Переходим в директорию где лежит файл APKBUILD.

Пишем `abuild checksum`

Потом `abuild -r -c`

Ну или `abuild checksum && abuild -r -c`

После успешной сборки обязательно `doas apk update`. Если вы собрали пакеты своим ключом, установите его публичную часть в `/etc/apk/keys` (`.rsa.pub` рядом с вашим `.rsa`), иначе apk пометит индекс как неподписанный/недоверенный.


Если всё собралось как надо, готовые пакеты вы можете найти примерно по такому пути (часть директории  `abuild/alpine-noctalia` у вас может отличатся если корневая директория проекта была переименована):

`~/.local/share/abuild/alpine-noctalia/x86_64`

Подключаем локальный репозиторий подобно подключению удалённых репо, первой строкой в `/etc/apk/repositories` пишем `~/.local/share/abuild/alpine-noctalia`

Ссылки на github репозитории представленных пакетов.

[Noctalia Shell](https://github.com/noctalia-dev/noctalia)

[Umbriel](https://github.com/noctalia-dev/umbriel)

[xdg-desktop-portal-umbriel](https://github.com/noctalia-dev/xdg-desktop-portal-umbriel)






