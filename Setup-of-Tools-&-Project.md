## Register HANA Trial Account
[http://account.hanatrial.ondemand.com](https://account.hanatrial.ondemand.com/)

## Install Tools
1. Download & Unzip [Eclipse Mars for Java EE](http://www.eclipse.org/downloads/packages/release/Mars/1)
2. Open Eclipse -> Help -> Install New Software https://tools.hana.ondemand.com/mars
3. Download & Unzip [HANA Cloud SDK - Tomcat 7](https://tools.hana.ondemand.com/sdk/neo-java-web-sdk-2.35.9.1.zi1)
4. Install Maven: [Tutorial](http://www.mkyong.com/maven/how-to-install-maven-in-windows/)
5. Optional: [Chrome Advanced Rest Client](https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo)

## Import & Run Project
1. Download & Unzip Project: [tutorial_base.zip](https://github.com/cheller/hcp-workshop/archive/tutorial_base.zip)
2. Open Eclipse -> File -> Import -> Maven -> Existing Maven Project
3. Right Click on Project -> Run as -> Run on Server -> Manually Define new Server -> SAP -> Java Web Tomcat 7 Server -> Set HANA Cloud SDK Location

## Add Logon User
Double-click on "Java Web Tomcat 7 Server" -> Tab Users -> + icon -> add User

Restart the Server.

## Access Application
Open your browser on [http://localhost:8080/todo](http://localhost:8080/todo)

The API you will implement will be located at [http://localhost:8080/todo/api/tasklist](http://localhost:8080/todo/api/tasklist)

## Final Solution
[tutorial_final.zip](https://github.com/cheller/hcp-workshop/archive/tutorial_final.zip)
[diff](https://github.com/cheller/hcp-workshop/commit/cbb1f942ce48941383b0273a5d61e4ae697e3044?diff=unified)
In your own interest, only use this as last resort :-)