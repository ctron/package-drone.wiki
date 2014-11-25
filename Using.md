How to use "Package Drone"
=========================

First of all, have a look at the test projects (the ones starting with "test.")

Configure Maven Tycho
-----------------------

Deploy your bundles and features (not repositories or products) using:

	<distributionManagement>
		<repository>
			<id>test</id>
			<url>http://localhost:8080/maven/2797D4EC-98F5-4EB7-BF60-2E9ABB8324AA</url>
		</repository>
	</distributionManagement>

and

    mvn deploy

Be sure to change the UUID of the channel!

Configure P2
---------------

Use <http://localhost:8080/p2/2797D4EC-98F5-4EB7-BF60-2E9ABB8324AA> as repository URL for P2.

Be sure to change the UUID of the channel!
