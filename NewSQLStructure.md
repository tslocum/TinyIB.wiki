To finish upgrading your board, execute the following on your MySQL database, based on how outdated your TinyIB installation was.

**Note:** Your posts table will most likely be named something other than `board_posts`! Replace it with the proper name of your posts table before executing.

## Oct 16 2014
```
ALTER TABLE `board_posts` ADD  `stickied` TINYINT( 1 ) NOT NULL DEFAULT  '0',
ADD  `moderated` TINYINT( 1 ) NOT NULL DEFAULT  '1';
ALTER TABLE `board_posts` ADD INDEX (  `stickied` );
ALTER TABLE `board_posts` ADD INDEX (  `moderated` );
```

## Aug 7th 2015
```
ALTER TABLE `board_posts` CHANGE `file` `file` TEXT;
```