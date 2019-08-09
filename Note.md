## SonarQube with Maven
* https://docs.sonarqube.org/latest/analysis/scan/sonarscanner-for-maven/
* https://docs.sonarqube.org/latest/analysis/analysis-parameters/

## Jenkins Plugins
* https://github.com/jenkinsci/job-fan-in-plugin
* https://wiki.jenkins.io/display/JENKINS/Join+Plugin
* https://wiki.jenkins.io/display/JENKINS/Publish+Over+SSH+Plugin
* https://wiki.jenkins-ci.org/display/JENKINS/Deploy+Plugin

## Selenium
* https://github.com/SeleniumHQ/selenium/wiki/Grid2

File node.json
```
{
  "capabilities":
  [
    {
      "browserName": "chrome",
      "maxInstances": 20,
      "seleniumProtocol": "WebDriver"
    }
  ]
}
```