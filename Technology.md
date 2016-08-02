This page is the hub for pages and discussions concerning what technologies will be used with VideoBrainz.

# Rough Architecture

Put an architectural description and/or diagram here...

# Technologies under consideration

## Client Side
* Browser Technologies
  * Node.js
* Library Languages
  * Python
  * Java
  * C#
  * C++
  * JavaScript

## Client-Server Interface Technologies
* JSON
* JSONP
* CORS

## Server Side
* Languages
  * Java
  * PHP
  * Python
  * JavaScript??

* Database
  * Traditional RDBMS
    * Postgres
    * MySQL / MariaDB
  * NoSQL
    * MongoDB
  * ORM's - Object Relational Mapper
    * SQL Alchemy
      * [[SQL Alchemy Evaluation]]

* Deployment / Hosting
  * Container
    * Docker
  * VM
    * VMWare
    * VirtualBox

# Current Technology Decisions

* Client Side
  * Browser Technologies
    * Node.js - Rationale: it's what BookBrainz is using.  Trying to maximize reuse possibilities.
  * Libraries
    * JavaScript - Rationale: we need to have this at a minimum.
    * Python - Rationale: I like Python (dukeja); and I'll want something I'm comfortable with when experimenting with stuff in the beginning
* Client-Server Interface Technologies
  * JSON - Rationale: This reflects my contention that all client-server access to the data should be via the web service.  And when talking about web services JSON is the defacto standard.
  * CORS - Rationale: goes along with JSON and is preferred over JSONP
* Server Side
  * Languages
    * Python - Rationale: because I like it; and BookBrainz had a good implementation going until they shifted to direct PostGres interfaces + server side JavaScript.  Not a fan of that approach.
  * Databases
    * PostGres 9.5 - Rationale: It's what is used in all the other Brainz projects that I'm aware of.  It's a perfectly good RDMS and there is no compelling reason to deviate from that.  Reject NoSQL approaches as a poor fit for the data model and use case.
    * Probably use SQLAlchemy - Rationale: because we (I) chose Python and it's the best out there for working with Python and an RDMS.
* Deployment/Hosting
  * Docker - Rationale: because that's the hosting direction Brainz is moving toward.
  * Vagrant/Packer/Ansible - Plan to use these to build the docker image because I know them an I'm comfortable with them. 