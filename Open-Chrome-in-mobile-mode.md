

```
Map<String, Object> mobileEmulation = new HashMap<>();

mobileEmulation.put("deviceName", "iPad Pro");
        
ChromeOptions opts = new ChromeOptions();
        
opts.setExperimentalOption("mobileEmulation", mobileEmulation);
        
WebDriver driver = new ChromeDriver(opts);
```