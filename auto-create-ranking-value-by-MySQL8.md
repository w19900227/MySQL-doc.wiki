## DEMO 
###  Table
	CREATE TABLE `demo_ranking` (
	    `id` bigint(20) NOT NULL AUTO_INCREMENT,
	    `amount` decimal(19,2) DEFAULT NULL,
	    `who` varchar(512) NOT NULL,
	    `stage` varchar(512) NOT NULL,
	    `order_value_rank` varchar(512),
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


---
## Query

### Example - A (1)
	select who, stage, amount,
	    RANK() OVER (
	       PARTITION BY stage
	       order by stage asc, amount desc
	       ) test_ranking_order
    from demo_ranking;

### Example - A (2)
	select who, stage, amount,
	    DENSE_RANK() OVER (
	       PARTITION BY stage
	       order by stage asc, amount desc
	       ) test_ranking_order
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

---
## Query & UPDATE

### Example A (1) - From [Example - A (1)]
	// Update
	update demo_ranking,
	    (select id,
		    RANK() OVER (
		       PARTITION BY stage
		       order by stage asc, amount desc
		       ) test_ranking_order
	    from demo_ranking) d
	set demo_ranking.`order_value_rank`=d.test_ranking_order
	where demo_ranking.`id`=d.id;

	// Display
	select who, stage, amount, order_value_rank,
	    RANK() OVER (
	       PARTITION BY stage
	       order by stage asc, amount desc
	       ) test_ranking_order
    from demo_ranking;


### Example A (2) - From [Example - A (2)]
	// Update
	update demo_ranking,
	    (select id,
		    DENSE_RANK() OVER (
		       PARTITION BY stage
		       order by stage asc, amount desc
		       ) test_ranking_order
	    from demo_ranking) d
	set demo_ranking.`order_value_rank`=d.test_ranking_order
	where demo_ranking.`id`=d.id;

	// Display
	select who, stage, amount, order_value_rank,
	    DENSE_RANK() OVER (
	       PARTITION BY stage
	       order by stage asc, amount desc
	       ) test_ranking_order
    from demo_ranking;


### Example - B (1) - From [Example - B (1)]
	// Update
	update demo_ranking,
	    (select id,
		    RANK() OVER (
		        order by stage asc, amount desc
		   ) test_ranking_order
	    from demo_ranking) d
	set demo_ranking.`order_value_rank`=d.test_ranking_order
	where demo_ranking.`id`=d.id;

	// Display
	select who, stage, amount, order_value_rank,
	    RANK() OVER (
	       order by stage asc, amount desc
	       ) test_ranking_order
    from demo_ranking;


### Example - B (2) - From [Example - B (2)]
	// Update
	update demo_ranking,
	    (select id,
		    DENSE_RANK() OVER (
		        order by stage asc, amount desc
		   ) test_ranking_order
	    from demo_ranking) d
	set demo_ranking.`order_value_rank`=d.test_ranking_order
	where demo_ranking.`id`=d.id;

	// Display
	select who, stage, amount, order_value_rank,
	    DENSE_RANK() OVER (
	       order by stage asc, amount desc
	       ) test_ranking_order
    from demo_ranking;