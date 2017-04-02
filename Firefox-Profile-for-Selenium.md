#### Setting firefox profile for windows OS 
goto: Windows run 
type: `firefox.exe -p profilemanager`
Create a new profile.

Add next 2 line in ScriptBase page where webdriver created.

    ProfilesIni profiles = new ProfilesIni();
    FirefoxProfile seleniumProfile = allProfiles.getProfile("selenium");
    WebDriver driver = new FirefoxDriver(seleniumProfile);


