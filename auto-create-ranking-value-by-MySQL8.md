## DEMO 
###  Table
	CREATE TABLE `demo_ranking` (
	    `id` bigint(20) NOT NULL AUTO_INCREMENT,
	    `amount` decimal(19,2) DEFAULT NULL,
	    `who` varchar(512) NOT NULL,
	    `stage` varchar(512) NOT NULL,
	    PRIMARY KEY (`id`)
	) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8mb4;


### Insert Data
	INSERT INTO `demo_ranking` (`amount`, `who`, `stage`)
	VALUES
	    (2.00, 'stage-1-who1', 'stage-1'),
	    (1.00, 'stage-1-who2', 'stage-1'),
	    (1.60, 'stage-1-who3', 'stage-1'),
	    (1.60, 'stage-1-who1', 'stage-1'),
	    (1.50, 'stage-1-who2', 'stage-1'),
	    (1.00, 'stage-1-who3', 'stage-1'),
	    (1.00, 'stage-1-who4', 'stage-1'),
	    (0.90, 'stage-1-who4', 'stage-1'),
	    (2.00, 'stage-2-who1', 'stage-2'),
	    (1.00, 'stage-2-who2', 'stage-2'),
	    (1.60, 'stage-2-who3', 'stage-2'),
	    (1.60, 'stage-2-who1', 'stage-2'),
	    (1.50, 'stage-2-who2', 'stage-2'),
	    (2.00, 'stage-3-who1', 'stage-3'),
	    (1.00, 'stage-3-who2', 'stage-3'),
	    (1.60, 'stage-3-who3', 'stage-3'),
	    (1.60, 'stage-3-who1', 'stage-3'),
	    (1.50, 'stage-3-who2', 'stage-3');


### Example - A (1)
	select who, stage, amount,
	    RANK() OVER (
	       PARTITION BY stage
	       order by stage asc, amount desc
	       ) order_value_rank
    from demo_ranking;


### Example - A (2)
	select who, stage, amount,
	    DENSE_RANK() OVER (
	       PARTITION BY stage
	       order by stage asc, amount desc
	       ) order_value_rank
	    from demo_ranking;


### Example - B (1)
	select who, stage, amount,
		RANK() OVER (
		   order by stage asc, amount desc
		   ) test_ranking_order
	from demo_ranking;


### Example - B (2)
	select who, stage, amount,
       DENSE_RANK() OVER (
           order by stage asc, amount desc
           ) test_ranking_order
       from demo_ranking;

