# **Welcome to our Fleet Vehicle Project!**
Here you can find documentation of the design and development of our project including: background, additional files and resources, and how to install our database.

## **Purpose:**
The purpose of our project is to create a database that provides an interactive user interface that allows both a user to input and retrieve information regarding TCNJ's vehicle fleet. This database is made to help TCNJ find the most cost efficient and environmentally friendly alternatives to their vehicle fleets. The database will allow the user to retrieve specific attributes of the data as well as compare data using boolean expressions. The database highlights different characteristics per vehicle and can also be updated by the administrator.
## **Stage IIa: Project Proposal Pitch** 
In this stage, we created a rough draft of what our database would solve and look like.
> * [Proposal Presentation](https://github.com/TCNJ-degoodj/cab-project-01-3/blob/da426f79c350a8992e5611a6f3d6e53663aa5a55/doc/2a/Group%203%20Proposal%20Slides.pdf)
> * [Rough Draft Proposal](https://github.com/TCNJ-degoodj/cab-project-01-3/blob/da426f79c350a8992e5611a6f3d6e53663aa5a55/doc/2a/Group%203%20Write%20Up%20Proposal.pdf)

## **Stage IIb: Project Proposal and Specifications** 
In this stage, we created our final draft for our proposal and database design idea.
> * [Project Proposal and Specifications [Final Draft]](https://github.com/TCNJ-degoodj/cab-project-01-3/blob/ff0984643c3a7817f9979c834e11cf2aea3be651/doc/2b/Project%20Proposal%20and%20Specifications.pdf)
> * [Input View [Revised]](https://github.com/TCNJ-degoodj/cab-project-01-3/blob/4ab5a1887e79744470f895b377f14d46d9160474/doc/2b/Input%20Screen%20(Revised).pdf)

## **Stage III – Elaboration: Database Model** 
In this stage we created a ER diagram and a relational schema for our database.
> * [ER Diagram](https://github.com/TCNJ-degoodj/cab-project-01-3/blob/d225a614794f2ff2dba0dc3e75c3908927bc2897/doc/3/ER%20Diagram%20(Revised).pdf)
> * [Relational Schema](https://github.com/TCNJ-degoodj/cab-project-01-3/blob/main/doc/Relational%20Schema%20(Revised).pdf)

## **Mid-Semester Overview:**
Here is an mid-semester overview of what we have accomplished.
> * [Mid-Semester Report](https://github.com/TCNJ-degoodj/cab-project-01-3/blob/218e0234668681d6d5da6e5e08552145ce987342/doc/Mid-Semester/Mid-Semester%20Report.pdf)
> * [Mid-Semester Presentation](https://github.com/TCNJ-degoodj/cab-project-01-3/blob/c21e92f5d2d69c3ce94cb646415ad6fd71ab4808/doc/Mid-Semester/Mid%20Semester%20Presentation.pdf)

## **Stage IV – Elaboration: Database Design**
In this stage we performed normalization on our relational schema to make sure it was in BCNF, demonstrated sample virtual tables, and gave a set of SQL queries.
> * [Database Design](https://github.com/TCNJ-degoodj/cab-project-01-3/blob/988579f82b03e8eb14847feb77b823333e467fcf/doc/4/Revised_%20Stage%20IV%20-%20Elaboration_%20Database%20Design%20(1).pdf)

## **Stage Va – Construction: Tables in PostgreSQL, Queries in SQL**
In this stage, we created CSV files with our data and created a SQL file that creates our database, tables, and views. We also created a python script to automate our INSERT SQL commands and inserted them into the SQL file. Lastly, we created a bash file that executes our python script, creates our database, and populates our tables.
> * [Bash File](https://github.com/TCNJ-degoodj/cab-project-01-3/blob/9a8de807df72236517f8b3bbb0ea3297a6df3bdf/doc/5a/build_db.sh)
> * [Python File](https://github.com/TCNJ-degoodj/cab-project-01-3/blob/9a8de807df72236517f8b3bbb0ea3297a6df3bdf/doc/5a/build_db.py)
> * [SQL File](https://github.com/TCNJ-degoodj/cab-project-01-3/blob/9a8de807df72236517f8b3bbb0ea3297a6df3bdf/doc/5a/database.sql)

## **Stage Vb – Construction: User Interface and Testing**
In this stage, we created a user interface for the user using flask and python. We thus integrated our tables of information into a website a user can use to make specific queries about our fleet vehicle database.
> * [Python Script](https://github.com/TCNJ-degoodj/cab-project-01-3/blob/b3a2598bdcdf3ab2fbefde61d13c225940697c02/doc/5b/app.py)
> * [Form HTML](https://github.com/TCNJ-degoodj/cab-project-01-3/blob/988579f82b03e8eb14847feb77b823333e467fcf/doc/5b/templates/my-form.html)
> * [Result HTML](https://github.com/TCNJ-degoodj/cab-project-01-3/blob/988579f82b03e8eb14847feb77b823333e467fcf/doc/5b/templates/my-result.html)

## **Stage VI – Transition: Testing and Final Project Presentation**
In this stage, we created a presentation to present a summary of our project and demonstrate the working of our module.
> * [Final Presentation](https://github.com/TCNJ-degoodj/cab-project-01-3/blob/508eb5fb4e235641be2eb801fbfb22d2f7738eb5/doc/6/Final%20Presentation.pdf)

## **Stage VII – Transition: Final Project Report**
In this stage, we compiled a Final Project Report where we cover all the materials throughout the semester we constructed that led us to our final product. 
> * [Project Report](https://github.com/arroyap1/cab-project-01-3/blob/1cb0ab5b7eed40f7f9a5b637274b266a9104ac33/doc/7/Final%20Report%20.pdf)
> * [Construction: Tables, Queries, and User Interface](https://github.com/TCNJ-degoodj/cab-project-01-3/blob/33c32cd783a9843393fb6c0e98605b098a5546da/doc/7/Construction:%20Tables,%20Queries,%20and%20User%20Interface/database.sql)


## **How To Install:**
### One time installation:
    #install python pip and psycopg2 packages
    sudo pacman -Syu
    sudo pacman -S python-pip python-psycopg2

    #install flask
    pip install flask
### Clone our GitHub
    git clone https://github.com/TCNJ-degoodj/cab-project-01-3
    #log into you GitHub account

     cd cab-project-01-3/doc/5a/
    chmod 755 build_db.sh
    ./build_db.sh
    cd ../5b/
### Usage
    export FLASK_APP=app.py
    flask run
    #then browse to http://127.0.0.1:5000/




