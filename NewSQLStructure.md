To finish upgrading your board, execute the following on your MySQL database, based on how outdated your TinyIB installation was.

**Note:** Your posts table will most likely be named something other than `board_posts`! Replace it with the proper name of your posts table before executing.

## 16 Oct 2014
```
ALTER TABLE `board_posts` ADD `moderated` TINYINT( 1 ) NOT NULL DEFAULT '1';
ALTER TABLE `board_posts` ADD INDEX (`moderated`);
```

## 7th Aug 2015
```
ALTER TABLE `board_posts` CHANGE `file` `file` TEXT;
```

## 21 Aug 2015
```
ALTER TABLE `board_posts` ADD `stickied` TINYINT( 1 ) NOT NULL DEFAULT '0',
ALTER TABLE `board_posts` ADD INDEX (`stickied`);
```