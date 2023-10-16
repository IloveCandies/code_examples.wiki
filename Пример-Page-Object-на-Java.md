
> **Пример реализации Page Object для автотестов**  
**Стек:** TestNG, Selenium(appium)  
**Файлы:** BaseTestAndroid.java, Instruments.java, ProfileScreen.java, TestProfile.java

**BaseTestAndroid** - класс с настройками от которого наследуются классы тестов  
Используется WebDriver а не AndroidDriver из - за того что работаем с Appium Studio (стоит UIAuthomator1) а также планировались тесты для iOS  

**Instruments** - класс с методами для работы с элементами страницы  

**ProfileScreen** - класс описывающий страницу с локаторами  

**TestProfile** - класс с тесовыми методами  

