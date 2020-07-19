Caspar CG CRN (Corona edition)

[Русский](https://github.com/Yurry7/client/wiki#%D0%9F%D1%80%D0%B8%D0%B2%D0%B5%D1%82)
## Hello!

This version of the client, Caspar CG CRN, is made for use in live news production on a small regional TV broadcaster.
It differs in the presence of additional indicators: current time, playlist (rundown) duration and remaining time counter.
The keys for launching the PLAY and PLAY NOW commands have been changed. Now it's SPACE and Shift + SPACE (was F2 and Shift + F2).
The boot image and icon have also been changed, which reminds of the need to observe safety measures :)

The current time indicator shows the system time of the computer on which the client is running.

The duration indicator has two modes: the duration of the selected events, and the duration from the current event to the end of the rundown.
The duration of all active rundown events is taken into account, regardless of the channel and layer.
Grouped events are counted as one event, the duration of which is equal to the duration of the group.
The number of frames per second (fps) is determined only for the first movie in the playlist (for the channel on which this video will be played), and is considered the same for the entire playlist.

The remaining time counter duplicates the OSC counter of the channel 1 layer 10. It also has two modes of operation: direct and countdown.

The client was tested only on Windows 10 x64 OS.



[English](https://github.com/Yurry7/client/wiki#hello!)
## Привет!

Эта версия клиента, Caspar CG CRN, сделана для использования в производстве живых новостей, на небольшом региональном телеканале.
Она отличается наличием дополнительных индикаторов: текущего времени, длительности плейлиста и счётчика оставшегося времени.
Изменены клавиши запуска команд PLAY и PLAY NOW. Теперь это SPACE и Shift + SPACE (было F2 и Shift + F2).
Также изменены загрузочная картинка и иконка, которые напоминают о необходимости соблюдать меры безопасности:)

Индикатор текущего времени показывает системное время компьютера, на котором запущен клиент.

Индикатор длительности имеет два режима: длительность выделенных событий, и длительность от текущего события до конца rundown.
Учитывается длительность всех событий активного rundown, независимо от канала и слоя.
Сгруппированные события считаются как одно событие, длительность которого равна длительности группы.
Количество кадров в секунду (fps) определяется только для первого видео в плейлисте (для канала, на котором это видео будет воспроизводиться), и считается одинаковым для всего плейлиста.

Счётчик оставшегося времени дублирует OSC счётчик десятого слоя первого канала. Он также имеет два режима работы: прямой и обратный отсчёт.

Клиент тестировался только на Windows 10 x64 OS.

