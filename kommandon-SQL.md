För att öppna mySQL:

    mysql -u 'name' -p    

För att skapa en ny tabell så följer du de här stegen:

    Create table TABLENAME (id int unsigned auto_increment, primary key (id)) engine = innodb;

För att radera eller lägga till fält:

    alter table TABLENAME add/drop (fält);

För att lägga til information i tabellen följ dessa steg:

    insert into TABLENAME (fält, fält, fält) values (value, value, value);

För att se information i tabellen:

    select * from TABLENAME;

För att se strukturen på tabellen:

    describe TABLENAME;

För att uppdatera informationen i tabellen, x är ett nummer eller värde i tabellen:

    update TABLENAME set COLUMN = x where COLUMN = x;

För att att använda en specefik databas använd denna:

    use databasename;

För att visa vad som finns i databasen använd detta:

    show databasename;

För att skapa ett index, gör att en tabell blir snabbare att söka på:

    create index;