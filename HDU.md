# Basic

Adding a new record to table `oj`.

```
INSERT INTO `NOJ`.`oj`(`oid`, `ocode`, `name`, `home_page`, `crawer_cli`, `submitter_cli`, `logo`, `status`) VALUES (8, 'hdu', 'HDU', 'http://acm.hdu.edu.cn', NULL, NULL, '/static/img/oj/hdu@2x.png', 1);
```

# Crawler

```
var failures = [], notExists = [];

var running = true;

var retries = 5;

var list = [];

function Crawler(con, retry = 1){
	if (!running) return;
	if (!con) return;
	if(con > 6549) return;
	$.ajax({
		type: 'GET',
		url: '/ajax/crawler',
		data: {
			name: "HDU",
			action: "crawl_problem",
			con: con,
			cached: false,
		},
		dataType: 'json',
		success: function(ret){
			if(ret.ret==200){
				if (con == 'all') {
					list = ret.data;
				} else {
					console.log("[Succeed] "+con);
				}
				Crawler(con+1);
			}
		}, error: function(xhr, type){
			console.log("[Failed] "+con);
			if (retry < retries && xhr.status == 500) {
				Crawler(con, retry + 1);
			} else {
				failures.push(con);
				Crawler(con+1);
			}
		}
	});
}
Crawler(1000);
```

# Submitter

Adding new compilers and judgers for HDU, like:

```
INSERT INTO `NOJ`.`compiler`(`coid`, `oid`, `comp`, `lang`, `lcode`, `icon`, `display_name`, `available`) VALUES (99, 8, 'c', 'cpp', '0', 'devicon-cplusplus-plain', 'G++', '1');
INSERT INTO `NOJ`.`compiler`(`coid`, `oid`, `comp`, `lang`, `lcode`, `icon`, `display_name`, `available`) VALUES (100, 8, 'c', 'c', '1', 'devicon-c-plain', 'GCC', '1');
INSERT INTO `NOJ`.`compiler`(`coid`, `oid`, `comp`, `lang`, `lcode`, `icon`, `display_name`, `available`) VALUES (101, 8, 'c', 'cpp', '2', 'devicon-cplusplus-plain', 'C++', '1');
INSERT INTO `NOJ`.`compiler`(`coid`, `oid`, `comp`, `lang`, `lcode`, `icon`, `display_name`, `available`) VALUES (102, 8, 'c', 'c', '3', 'devicon-c-plain', 'C', '1');
INSERT INTO `NOJ`.`compiler`(`coid`, `oid`, `comp`, `lang`, `lcode`, `icon`, `display_name`, `available`) VALUES (103, 8, 'pascal', 'pascal', '4', 'devicon-devicon-plain', 'Pascal', '1');
INSERT INTO `NOJ`.`compiler`(`coid`, `oid`, `comp`, `lang`, `lcode`, `icon`, `display_name`, `available`) VALUES (104, 8, 'java', 'java', '5', 'devicon-java-plain', 'Java', '1');
INSERT INTO `NOJ`.`compiler`(`coid`, `oid`, `comp`, `lang`, `lcode`, `icon`, `display_name`, `available`) VALUES (105, 8, 'csharp', 'charp', '6', 'devicon-csharp-plain', 'C#', '1');
```

# Judger

Modify your queue worker, adding HDU to the end.

```
php artisan queue:work --queue=hdu
```