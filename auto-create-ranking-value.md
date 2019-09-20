## DEMO 
###  Table
    CREATE TABLE `member_ranking` (
    `id` bigint(20) NOT NULL AUTO_INCREMENT,
    `create_time` datetime NOT NULL,
    `update_time` datetime NOT NULL,
    `amount` decimal(19,2) DEFAULT NULL,
    `external_data` varchar(512) DEFAULT NULL,
    `ranking_tag` varchar(255) NOT NULL,
    `tag` int(11) NOT NULL,
    `who_id` varchar(512) NOT NULL,
    PRIMARY KEY (`id`),
    UNIQUE KEY `UK8j8s4hnupukt41quf3tlqdmo2` (`tag`,`who_id`,`ranking_tag`)
    ) ENGINE=InnoDB AUTO_INCREMENT=16 DEFAULT CHARSET=utf8mb4;
    
### Insert Data
    INSERT INTO `member_ranking` (`create_time`, `update_time`, `amount`, `external_data`, `ranking_tag`, `tag`, `who_id`) VALUES
    ('2019-08-29 16:57:11', '2019-09-06 18:00:33', 2.00, 'external_data', 'tag', 1, 'who1'),
    ('2019-08-29 16:57:11', '2019-09-06 18:00:33', 1.00, 'external_data', 'tag', 1, 'who2'),
    ('2019-08-29 16:57:11', '2019-09-06 18:00:33', 1.60, 'external_data', 'tag', 1, 'who3'),
    ('2019-08-29 16:57:32', '2019-09-06 18:00:33', 1.60, 'external_data', 'tag', 0, 'who1'),
    ('2019-08-29 16:57:32', '2019-09-06 18:00:33', 1.50, 'external_data', 'tag', 0, 'who2'),
    ('2019-08-29 16:57:32', '2019-09-06 18:00:33', 1.00, 'external_data', 'tag', 0, 'who3'),
    ('2019-08-29 16:57:32', '2019-09-06 18:00:15', 1.00, 'external_data', 'tag2', 0, '1'),
    ('2019-08-29 16:57:32', '2019-09-06 18:00:15', 1.00, 'external_data', 'tag2', 0, '2'),
    ('2019-08-29 16:57:32', '2019-09-06 18:00:33', 1.00, 'external_data', 'tag', 0, 'who4'),
    ('2019-08-29 16:57:32', '2019-09-06 18:00:33', 0.90, 'external_data', 'tag', 1, 'who4');


### Example - A

    SELECT r.who_id, r.amount, rank_value
    FROM 
        (SELECT who_id, amount,
        @prev := @curr, @curr := amount,
        @rank := IF(@prev = @curr, @rank, @rank +1) as rank_value
        FROM member_ranking, (SELECT @curr:=null, @pre:=null, @rank:=0) nil
        WHERE ranking_tag = "tag"
        ORDER BY amount DESC) r
        
![Example-A](https://github.com/w19900227/MySQL-doc/blob/master/auto-create-ranking-value/Example-A.png)

### Example - B
	SELECT r.who_id, r.amount, rank_value
	FROM 
		(SELECT who_id, amount,
		@prev := @curr, @curr := amount,
		@last_rank := @last_rank+1,
		@rank := IF(@prev = @curr, @rank, @last_rank) as rank_value
		FROM member_ranking, (SELECT @curr:=null, @pre:=null, @last_rank:=0, @rank:=0) nil
		WHERE ranking_tag = "tag"
		ORDER BY amount DESC) r
		
![Example-B](https://github.com/w19900227/MySQL-doc/blob/master/auto-create-ranking-value/Example-B.png)

### Example - C
	SELECT who_id, amount,
	@rank := @rank+1 as rank_value
	FROM member_ranking, (SELECT @rank:=0) nil
	WHERE ranking_tag = "tag"
	ORDER BY amount DESC
![Example-C](https://github.com/w19900227/MySQL-doc/blob/master/auto-create-ranking-value/Example-C.png)
