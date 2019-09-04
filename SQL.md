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

## Twitter-kopia

Skapa ett nytt table:

    create table tweet (id int unsigned auto_increment, body varchar(140) not null, primary key (id)) engine=innobd;

    alter table tweet add created_at timestamp null, add updated_at timestamp null;

    alter table tweet add author varchar(100) not null;

**Users

    create table user (id int unsigned auto_increment, primary key (id)) engine_innodb;

    alter table user add name varchar(32) not null;

    alter table user add password varchar(255) not null;

    alter table user add email varchar(255) not null unique;

    insert into tweet (body, created_at, updated_at, author) values ("message", now(), now(), "author");

    update tweet set body/author = "message"/"name", updated_at = now() where id = *;



    