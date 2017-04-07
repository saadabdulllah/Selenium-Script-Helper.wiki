#### Setting firefox profile for windows OS 

Windows->run-> tupe : `firefox.exe -p profilemanager`

MacOS terminal command : `/Applications/Firefox.app/Contents/MacOS/firefox-bin -P`

Create a new profile.

Add next 2 line in ScriptBase page where webdriver created.

    ProfilesIni profiles = new ProfilesIni();
    FirefoxProfile seleniumProfile = allProfiles.getProfile("selenium");
    WebDriver driver = new FirefoxDriver(seleniumProfile);


