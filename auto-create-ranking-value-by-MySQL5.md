## DEMO 
###  Table
    CREATE TABLE `demo_ranking` (
        `id` bigint(20) NOT NULL AUTO_INCREMENT,
        `amount` decimal(19,2) DEFAULT NULL,
        `who` varchar(512) NOT NULL,
        PRIMARY KEY (`id`)
    ) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8mb4;
    
### Insert Data
    INSERT INTO `demo_ranking` (`amount`, `who`)
    VALUES
        (2.00, 'who1'),
        (1.00, 'who2'),
        (1.60, 'who3'),
        (1.60, 'who1'),
        (1.50, 'who2'),
        (1.00, 'who3'),
        (1.00, 'who4'),
        (0.90, 'who4');

### Example - A

    SELECT r.who, r.amount, rank_value
    FROM 
        (SELECT who, amount,
        @prev := @curr, @curr := amount,
        @rank := IF(@prev = @curr, @rank, @rank +1) as rank_value
        FROM demo_ranking, (SELECT @curr:=null, @pre:=null, @rank:=0) nil
        ORDER BY amount DESC) r
        
![Example-A](https://github.com/w19900227/MySQL-doc/blob/master/auto-create-ranking-value/Example-A.png)

### Example - B
	SELECT r.who, r.amount, rank_value
	FROM 
		(SELECT who, amount,
		@prev := @curr, @curr := amount,
		@last_rank := @last_rank+1,
		@rank := IF(@prev = @curr, @rank, @last_rank) as rank_value
		FROM demo_ranking, (SELECT @curr:=null, @pre:=null, @last_rank:=0, @rank:=0) nil
		ORDER BY amount DESC) r
		
![Example-B](https://github.com/w19900227/MySQL-doc/blob/master/auto-create-ranking-value/Example-B.png)

### Example - C
	SELECT who, amount,
	@rank := @rank+1 as rank_value
	FROM demo_ranking, (SELECT @rank:=0) nil
	ORDER BY amount DESC
![Example-C](https://github.com/w19900227/MySQL-doc/blob/master/auto-create-ranking-value/Example-C.png)
