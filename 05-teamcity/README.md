<img width="1030" height="568" alt="image" src="https://github.com/user-attachments/assets/42b73b57-a807-40d9-8ebf-0cd73244642c" /># Домашнее задание к занятию 11 «Teamcity»

## Подготовка к выполнению

1. В Yandex Cloud создайте новый инстанс (4CPU4RAM) на основе образа `jetbrains/teamcity-server`.

### Ответ:

<img width="800" height="204" alt="image" src="https://github.com/user-attachments/assets/083eb004-03e9-439e-b8f8-23a2f282a39e" />

2. Дождитесь запуска teamcity, выполните первоначальную настройку.

### Ответ:

<img width="940" height="478" alt="image" src="https://github.com/user-attachments/assets/667b8c3c-0fa8-445a-bd8e-235be9072305" />

3. Создайте ещё один инстанс (2CPU4RAM) на основе образа `jetbrains/teamcity-agent`. Пропишите к нему переменную окружения `SERVER_URL: "http://<teamcity_url>:8111"`.

### Ответ:

<img width="855" height="42" alt="image" src="https://github.com/user-attachments/assets/c0b404d0-6c5b-4b22-b12f-9ebd91c6e5ea" />

4. Авторизуйте агент.

### Ответ:

<img width="922" height="425" alt="image" src="https://github.com/user-attachments/assets/1be8920d-baca-4520-8560-d1d04df45b4f" />

5. Сделайте fork [репозитория](https://github.com/aragastmatb/example-teamcity).

### Ответ:

https://github.com/world12hub/example-teamcity

6. Создайте VM (2CPU4RAM) и запустите [playbook](./infrastructure).

### Ответ:

<img width="837" height="45" alt="image" src="https://github.com/user-attachments/assets/30c7997e-e495-492a-a3ae-44c46e0a220b" />

<img width="1069" height="82" alt="image" src="https://github.com/user-attachments/assets/6c13a42a-c4ea-402f-b450-7c4e97393dcd" />


## Основная часть

1. Создайте новый проект в teamcity на основе fork.

### Ответ:

<img width="1012" height="497" alt="image" src="https://github.com/user-attachments/assets/6e3b4dbb-ac6f-4727-96ef-0e7ec5e8bf8d" />

2. Сделайте autodetect конфигурации.

3. Сохраните необходимые шаги, запустите первую сборку master.

### Ответ:

<img width="1234" height="649" alt="image" src="https://github.com/user-attachments/assets/cf2a4bd0-0bc5-4075-911a-b9d08c137e92" />


4. Поменяйте условия сборки: если сборка по ветке `master`, то должен происходит `mvn clean deploy`, иначе `mvn clean test`.

### Ответ:

<img width="969" height="266" alt="image" src="https://github.com/user-attachments/assets/544348be-ff0f-455a-93de-9bb211d2f588" />

5. Для deploy будет необходимо загрузить [settings.xml](./teamcity/settings.xml) в набор конфигураций maven у teamcity, предварительно записав туда креды для подключения к nexus.

### Ответ:

<img width="608" height="214" alt="image" src="https://github.com/user-attachments/assets/f0717829-0cca-48b6-b00b-3afd08fd51d0" />

<img width="1003" height="334" alt="image" src="https://github.com/user-attachments/assets/96806940-eb5b-4723-92e0-6d76756ad3d7" />

6. В pom.xml необходимо поменять ссылки на репозиторий и nexus.

### Ответ:

https://github.com/world12hub/example-teamcity/blob/master/pom.xml

7. Запустите сборку по master, убедитесь, что всё прошло успешно и артефакт появился в nexus.

### Ответ:

<img width="873" height="416" alt="image" src="https://github.com/user-attachments/assets/d58beed8-0170-4d23-91e8-e2fff1a2d2bf" />

8. Мигрируйте `build configuration` в репозиторий.

### Ответ:

<img width="821" height="453" alt="image" src="https://github.com/user-attachments/assets/e362f203-6812-4d04-bb26-7913478215dc" />

9. Создайте отдельную ветку `feature/add_reply` в репозитории.

### Ответ:

Создана ветка `feature/add_reply` https://github.com/world12hub/example-teamcity/tree/feature/add_reply

10. Напишите новый метод для класса Welcomer: метод должен возвращать произвольную реплику, содержащую слово `hunter`.

### Ответ:

https://github.com/world12hub/example-teamcity/blob/feature/add_reply/src/main/java/plaindoll/Welcomer.java

11. Дополните тест для нового метода на поиск слова `hunter` в новой реплике.

### Ответ:

https://github.com/world12hub/example-teamcity/blob/feature/add_reply/src/test/java/plaindoll/WelcomerTest.java

12. Сделайте push всех изменений в новую ветку репозитория.

### Ответ:

Информация в ветке **feature/add_reply**: https://github.com/world12hub/example-teamcity/tree/feature/add_reply/src

13. Убедитесь, что сборка самостоятельно запустилась, тесты прошли успешно.

### Ответ:

<img width="1475" height="483" alt="image" src="https://github.com/user-attachments/assets/24e82a90-46df-412f-8483-7bd58ddc2185" />

14. Внесите изменения из произвольной ветки `feature/add_reply` в `master` через `Merge`.

### Ответ:

<img width="1048" height="582" alt="image" src="https://github.com/user-attachments/assets/1a19bd15-2154-40c9-89c5-3d9cc151c11b" />

15. Убедитесь, что нет собранного артефакта в сборке по ветке `master`.

### Ответ:

<img width="876" height="203" alt="image" src="https://github.com/user-attachments/assets/c97286e1-bde2-4b0d-a66f-3c5c941fa1a7" />

16. Настройте конфигурацию так, чтобы она собирала `.jar` в артефакты сборки.

### Ответ:

<img width="917" height="193" alt="image" src="https://github.com/user-attachments/assets/241f87fa-3067-416a-b198-045fd465c38d" />

17. Проведите повторную сборку мастера, убедитесь, что сбора прошла успешно и артефакты собраны.

### Ответ:

<img width="1548" height="558" alt="image" src="https://github.com/user-attachments/assets/0a7640b3-f0de-47e9-8352-c92e6e022565" />


18. Проверьте, что конфигурация в репозитории содержит все настройки конфигурации из teamcity.

### Ответ:

<img width="1030" height="568" alt="image" src="https://github.com/user-attachments/assets/2c9b7152-19b5-4375-a613-289ff088fb8c" />

19. В ответе пришлите ссылку на репозиторий.

### Ответ:

https://github.com/world12hub/example-teamcity

---

### Как оформить решение задания

Выполненное домашнее задание пришлите в виде ссылки на .md-файл в вашем репозитории.

---
