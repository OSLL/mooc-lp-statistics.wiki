Selenium для работы с Firefox требует geckodriver.

Чтобы запустить тесты в Firefox нужно:

1. Скачать драйвер https://github.com/mozilla/geckodriver/releases и распаковать в папку **App/selenium_test**
2. Добавить этот файл в **gitignore** и ни в коем случае его (geckodriver) не комитить
3. Запускать тесты только из директории **App/selenium_test** командой **PATH=./:$PATH python ./main.py http://mooc-lp-statistics/** или с помощью скрипта **run_selenium_test_in_firefox.sh**
