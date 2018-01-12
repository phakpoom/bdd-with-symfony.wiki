ตัว behat จะอ่านไฟล์ `behat.yml` จาก root project ของเรา

ตั้งค่าเบื้องต้น `behat.yml`

```yml
imports:
    - src/Behat/Resources/config/suites.yml # path ของ suites

default:
    extensions:
        FriendsOfBehat\SymfonyExtension:
            kernel:
                bootstrap: 'vendor/autoload.php' # อันนี้เป็น path ของ autoload ของโปรเจคเรา

        FriendsOfBehat\CrossContainerExtension: ~ # เราจะสามารถใช้ service ของ symfony ได้ใน Context (เดี่ยวจะอธิบายในหัวข้อหลัง ๆ)
        FriendsOfBehat\ContextServiceExtension:
            imports:
                - "src/Behat/Resources/config/services.xml" # path ของ services สำหรับ behat

        FriendsOfBehat\SuiteSettingsExtension:
            paths:
                - "features" # path ของ feature เรา (gherkin syntax)

```