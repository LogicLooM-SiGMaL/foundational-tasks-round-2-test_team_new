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
