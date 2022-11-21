## Setting up project using IntelliJ IDEA
### Cloning project
1. Open IntelliJ IDEA
2. Create new project from GIT repository
* If no project is opened, then
Select "Projects" and then "Get from VCS"

![New Project from Welcome screen](https://github.com/AccTABootcamp/selenium_java_basic/blob/master/img/setup/new_project_get_from_vcs.png)

* If existing project is opened, then
Select "File" -> "New" -> "Project from Version Control..."

![New Project from Development screen](https://github.com/AccTABootcamp/selenium_java_basic/blob/master/img/setup/new_project_get_from_vcs_2.png)

3. Set "URL" and "Directory" for the project
* Use `https://github.com/AccTABootcamp/cucumber_java_basic` for "URL"
![Getting project clone link](https://github.com/AccTABootcamp/selenium_java_basic/blob/master/img/setup/copy_clone_url.png)
![Creating project from Git repo](https://github.com/AccTABootcamp/cucumber_java_basic/blob/master/img/new_project_from_vcs_popup.png)

4. Select "Clone"
* Select how to open project if asked - "This Window" or "New Window" (presence of this pop-up is controlled by user settings)

### Setting up Java and libraries
1. Select "File" -> "Project Structure..."

![Open Project Structure](https://github.com/AccTABootcamp/selenium_java_basic/blob/master/img/setup/open_project_structure.png)

2. Set Project SDK to Java 15 and Project language level to 8

![Project Structure](https://github.com/AccTABootcamp/cucumber_java_basic/blob/master/img/intellij_project_sdk.png)

### Add plugins
To handle syntax correctly in IntelliJ, we need to install 2 plugins
1. Select "File" -> "Settings..."
2. In the opened popup select "Plugins" section in the left side and "Marketplace" on the top
3. Search for "cucumber" and then install "Cucumber for Java"

![Cucumber for Java plugin](https://github.com/AccTABootcamp/cucumber_java_basic/blob/master/img/intellij_plugins_cucumber.png)

4. Search for "gherkin" and then install "Gherkin"

![Gherkin plugin](https://github.com/AccTABootcamp/cucumber_java_basic/blob/master/img/intellij_plugins_gherkin.png)

5. Restart IntelliJ IDEA (this ensures that plugins are correctly loaded)


## Troubleshooting
### Update Webdrivers
If error is states that driver does not support Chrome version:

![Chrome driver error](https://github.com/AccTABootcamp/cucumber_java_basic/blob/master/img/chromedriver_version_error.png)

1. Go to [Install browser drivers](https://www.selenium.dev/documentation/webdriver/getting_started/install_drivers/)
2. Select Browser (e.g. Chromium/Chrome)
3. From the opened page select version that matches your OS and browser version
4. After download has completed, extract executable from the archive and copy to projects `/lib` directory (overwrite existing file if needed)

### Mac error when trying to open chromedriver
Error: `"chromedriver" cannot be opened because the developer cannot be verified"`

![Mac error](https://github.com/AccTABootcamp/cucumber_java_basic/blob/master/img/mac_error.png)

1. Open terminal
2. Go into the "project folder"/lib"
E.g., if you cloned project to /Users/username/code/cucumber_java_basic, do:
`cd /Users/username/code/cucumber_java_basic/lib`
3. Then execute:
`xattr -d com.apple.quarantine chromedriver`
(this will remove extended attribute "com.apple.quarantine" from chromedriver file)
