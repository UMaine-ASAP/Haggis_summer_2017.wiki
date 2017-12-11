This is automatically ignored by Github, and must be created within local directories.
Items highlighted in bold should be replaced with the indicated local values.
***
`<?php`
`class Db {`
 	`private static $instance = NULL;`
	`private function __construct() {}`
	`private function __clone() {}`
 	`public static function getInstance() {`
		`if (!isset(self::$instance)) {`
			`$pdo_options[PDO::ATTR_ERRMODE] = PDO::ERRMODE_EXCEPTION;`
			`self::$instance = new PDO('mysql:host=localhost;dbname=**[LOCAL DATABASE NAME]**', '**[LOCAL DATABASE USERNAME]**', '**[LOCAL DATABASE PASSWORD]**', $pdo_options);`
		`}`
		`return self::$instance;`
	`}`
`}`
`?>`
