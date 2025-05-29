# Please write your answers for Task 2 here ...

## Activity 1

    SELECT name, rank
    FROM crew;

## Activity 2

    SELECT ship_name, ship_type
    FROM ships;

## Activity 3

    SELECT map_name, treasure_location
    FROM maps;

## Activity 4

    SELECT name, ship_name
    FROM crew, ships
    WHERE crew.ship_id = ships.ship_id;

## Activity 5

    SELECT
    ships.ship_name,
    routes.start_location,
    routes.end_location,
    routes.distance_km
    FROM ships
    JOIN routes ON ships.ship_id = routes.ship_id
    order by routes.distance_km

## Activity 6

    SELECT rank, COUNT(*) 
    FROM crew
    GROUP BY rank;

## Activity 7

#### Ships table have no attribue map_id therefore added this attribute in schema
    
    ALTER TABLE ships ADD COLUMN map_id INT;

#### Establish a relationship between ships and maps using a foreign key

    ALTER TABLE ships
    ADD CONSTRAINT fk_map_id
    FOREIGN KEY (map_id)
    REFERENCES maps(map_id);

#### map_id 1  to "The Black Pearl"
    
    UPDATE ships
    SET map_id = 1
    WHERE ship_name = 'The Black Pearl';

#### Get treasure map associated with The Black Pearl
    SELECT m.map_name, m.treasure_location
    FROM ships s
    JOIN maps m ON s.map_id = m.map_id
    WHERE s.ship_name = 'The Black Pearl';

## Activity 8

    SELECT ships.ship_name, COUNT(crew.crew_id) AS crew_count
    FROM ships
    JOIN crew ON ships.ship_id = crew.ship_id
    GROUP BY ships.ship_id, ships.ship_name
    ORDER BY crew_count DESC
    