Лаб. по ОС и сети №1
Выполнила Ромейко Маргарита ИЭ-25

1. Установка виртуальной машины:
Создала новую виртуальную машину, выделив для неё 4 ГБ оперативной памяти и 20 ГБ жёсткого диска.

<img width="500" height="400" alt="2026-12-26_00-50-40" src="https://github.com/user-attachments/assets/1c90d71a-9a74-43a8-81bc-85158f281ad6" />

3. Установка Debian:
Скачала ISO-образ Debian и установила его на виртуальную машину.

Настроила основные параметры

<img width="500" height="300" alt="2026-12-26_03-36-40" src="https://github.com/user-attachments/assets/21e10165-9301-4e12-b76f-f631b6042d89" />


3. Обновление системы:
Настроила подключение к интернету через NAT и Bridged.
 Выполнила обновление системы с помощью sudo apt-get update и sudo apt-get upgrade.


<img width="500" height="130" alt="2026-12-26_00-47-02" src="https://github.com/user-attachments/assets/24d6f8a6-2c66-4224-ab98-6f48b23b3f3d" /> 
.

<img width="500" height="130" alt="2026-12-26_01-54-52" src="https://github.com/user-attachments/assets/74aca702-fd87-470e-a048-da56e4ef149b" />


5. Настройка SSH:
Установила и настроила SSH-сервер.

Установка пакетов SSH

<img width="500" height="100" alt="2026-12-26_02-05-27" src="https://github.com/user-attachments/assets/e77467bf-290c-408f-b893-ab4f595a3948" />

Установила службу SSH в автозагрузку

<img width="500" height="200" alt="2026-12-26_02-09-53" src="https://github.com/user-attachments/assets/73019ecd-4d29-4048-b9c3-b831ea825679" />


Подключилась по SSH с основного ПК к виртуальной машине

По паролю:

<img width="700" height="97" alt="2026-12-26_03-07-01" src="https://github.com/user-attachments/assets/9d8d360e-f944-4874-ad44-ea4255f096c3" />.

<img width="703" height="250" alt="2026-12-26_03-07-57" src="https://github.com/user-attachments/assets/f74af1e2-3468-4672-8960-6c3925572367" />

По ключу:

Создала ключ SSH по типу шифрования : ed25519

<img width="500" height="300" alt="2026-12-26_03-13-03" src="https://github.com/user-attachments/assets/b97fdb11-b28b-48a6-a739-2de34b94cfd5" />


Создала директорию .shh для ключа (+проверка, что дир. создана корректно)

<img width="600" height="150" alt="2026-12-26_03-19-06" src="https://github.com/user-attachments/assets/2614efbe-cf03-407f-8800-013a4299308d" />

В файл с ключом записала ключ-pub (замок) с хоста

Установила права доступа к директории .shh и файлу с ключом-pub (для корректной работы)

<img width="500" height="300" alt="2026-12-26_03-27-46" src="https://github.com/user-attachments/assets/2760c367-479a-43e6-b646-9c73eedea555" />
