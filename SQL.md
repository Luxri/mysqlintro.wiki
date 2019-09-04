# Kommandon

Kom ihåg att starta om mysql

    sudo service mysql restart

## Skapa en ny user

    grant all privileges on *.* to 'username'@'localhost' identified by 'password';

## Ny databas 

    create database name;
    use test
    show tables;
    create table test (id int unsigned auto_increment, primary key (id)) engine=innobd;
    describe test; (Visa hur det ser ut)
    alter table test add body varchar(255) not null;
    insert into test (body) values ("")

    