# Cucumber Test Automation Project

## 📌 Proje Hakkında
Bu proje **Java**, **Cucumber** ve **Selenium WebDriver** kullanılarak hazırlanmış bir test otomasyon projesidir.  
Senaryolar **Gherkin** formatında yazılmış olup `features` klasöründe yer almaktadır.  
Step Definition dosyaları, sayfalara göre ayrılmış class'lar halinde **step definitions** package'ında tutulmaktadır.  
Testler **CukesRunner** üzerinden veya **Maven** komutları ile çalıştırılabilmektedir.

## 🛠 Kullanılan Teknolojiler
- **Java**
- **Cucumber** (BDD yaklaşımı)
- **Selenium WebDriver**
- **JUnit / TestNG** (tercihe göre)
- **Maven** (bağımlılık yönetimi ve test çalıştırma)

## 📂 Proje Yapısı
```plaintext
├── src
│   ├── main
│   │   └── java
│   │       └── utilities/        # Driver, ConfigReader vb. yardımcı sınıflar
│   ├── test
│   │   ├── java
│   │   │   ├── step_definitions/ # Step definition class'ları
│   │   │   ├── runners/          # CukesRunner vb. runner class'ları
│   │   │   └── pages/            # Page Object Model sınıfları
│   │   └── resources
│   │       └── features/         # Gherkin formatında senaryo dosyaları
└── pom.xml                       # Maven bağımlılıkları

## 🚀 Projeyi Çalıştırma

### IntelliJ IDEA ile:

1. Maven bağımlılıklarını indir:  
   `mvn clean install`

2. `CukesRunner.java` dosyasını çalıştır:  
   Sağ tık > Run ‘CukesRunner’

### Maven üzerinden terminal ile:

```bash
mvn test
```

## 📝 Gherkin ile Senaryo Yazımı

Tüm senaryolar `src/test/resources/features` klasöründe yazılır. Örnek:

```gherkin
Feature: Kullanıcı girişi

  Scenario: Geçerli bilgilerle giriş
    Given kullanıcı login sayfasındadır
    When kullanıcı geçerli "kullaniciAdi" ve "sifre" bilgilerini girer
    Then kullanıcı ana sayfaya yönlendirilmelidir
```

## 🔍 Step Definitions

Her `.feature` dosyasındaki adımların karşılığı `stepdefinitions` paketindeki Java sınıflarında yazılır. Bu sınıflar, sayfa bazlı veya modül bazlı olarak ayrılmıştır.

```java
@Given("kullanıcı login sayfasındadır")
public void kullanici_login_sayfasindadir() {
    Driver.get().get("https://example.com/login");
}
```

## 🖥️ Driver Yönetimi

Selenium WebDriver işlemleri `utilities/Driver.java` sınıfı üzerinden kontrol edilir. Singleton yapıdadır ve tarayıcıyı tek noktadan yönetir.

```java
public class Driver {
    private static WebDriver driver;

    public static WebDriver get() {
        if (driver == null) {
            driver = new ChromeDriver();
            driver.manage().window().maximize();
        }
        return driver;
    }

    public static void closeDriver() {
        if (driver != null) {
            driver.quit();
            driver = null;
        }
    }
}
```

## 📊 Raporlama

Testler çalıştırıldığında otomatik olarak rapor üretilir. Rapor klasörü genellikle aşağıdaki yoldadır:

```
/target/cucumber-reports/
```

Kullanılan raporlama sistemine göre HTML çıktısı, ekran görüntüsü veya detaylı hata mesajları içerebilir.

## 🧪 Test Koşum Sınıfı: CukesRunner.java

```java
@Suite
@IncludeEngines("cucumber")
@SelectClasspathResource("features")
@ConfigurationParameter(key = GLUE_PROPERTY_NAME, value = "stepdefinitions")
@ConfigurationParameter(key = PLUGIN_PROPERTY_NAME, value = "pretty")
public class CukesRunner {}
```

> Gerekli importlar:

```java
import org.junit.platform.suite.api.*;
import static io.cucumber.junit.platform.engine.Constants.*;
```

## 🔄 Hooks (Opsiyonel)

Senaryo öncesi/sonrası işlemler için `Hooks.java` kullanılabilir:

```java
@Before
public void setUp() {
    Driver.get();
}

@After
public void tearDown() {
    Driver.closeDriver();
}
```

## 📌 Notlar

- Kodlar, proje modülerliğini koruyacak şekilde yapılandırılmıştır.
- `features`, `stepdefinitions` ve `runner` yapısı ayrıdır.
- Senaryolar Türkçe Gherkin sözdizimiyle yazılmıştır.
- Raporlar test sonrası otomatik olarak oluşturulur.
- Maven üzerinden kolayca build ve test edilebilir.

## 👤 Hazırlayan

Bu framework, tamamen kişisel ihtiyaçlara özel olarak yapılandırılmıştır ve Java + Cucumber + Selenium üçlüsünü verimli bir şekilde entegre eder.
