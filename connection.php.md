This is automatically ignored by Github, and must be created within local directories.
LOCALDATABASENAME, LOCALUSERNAME, and LOCALPASSWORD should be replaced with the values that your local installation uses for a MYSQL database
***

`<?php
class Db {
 	private static $instance = NULL;
	private function __construct() {}
	private function __clone() {}
 	public static function getInstance() {
		if (!isset(self::$instance)) {
			$pdo_options[PDO::ATTR_ERRMODE] = PDO::ERRMODE_EXCEPTION;
			self::$instance = new PDO('mysql:host=localhost;dbname=LOCALDATABASENAME', 'LOCALUSERNAME', 'LOCALPASSWORD', $pdo_options);
		}
		return self::$instance;
	}
}
?>```

