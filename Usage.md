Для использования данного скрипта (под Windows) необходимы:
* Python 2.7.12 + Command-Line Tools
* MatplotLib - http://matplotlib.org/users/installing.html
* pillow - https://pillow.readthedocs.io/en/3.4.x/installation.html
* ReportLab - http://www.reportlab.com/opensource/installation/

Команды для установки необходимых пакетов через pip:
* python -m pip install -U pip setuptools
* python -m pip install matplotlib
* pip install Pillow
    - pillow не выпускает пакеты под linux. Скорее всего необходима будет вторая версия скрипта, использующая встроенные пакеты, сожержащие pillow.
* pip install reportlab



После этого скрипт готов к работе. Скачайте папку interview2pdf или файлы interview2csv.py, csv2pdf.py и interview2pdf.py по отельности и сохраните их в одну папку.
В WindowsShell перейдите в папку со скриптом interview2pdf.py и используйте команду следующего вида:

python interview2pdf.py pathFrom=value [pathTo=value [type=value [chartType=value] [comments=value]]]]  , где 
* pathFrom - путь к файлу с результатами опроса (обязательный параметр)
* pathTo - путь(имя) к файлу-отчету (с раширением .pdf) (необязательный параметр)
* type = full|common - тип данных (полные - с полями "семестр", "направление" и т.д. или общие) (необязательный параметр)
* chartType = pie|bar - тип графиков для full отчетов (необязательный параметр)
* comments - путь к файлу со значениями заголовков вопросов, на которые необходимо дать развернутый ответ.

Параметры можно указывать в произвольном порядке. Если опущены некоторые значения - будут использованы значения по умолчанию:
* pathTo=results.txt
* type=full
* chartType=pie
* comments - не определено. В качестве значения используется "Оставьте комментарий:"