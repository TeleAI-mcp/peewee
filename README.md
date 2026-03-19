# peewee

[![Build Status](https://travis-ci.org/coleifer/peewee.png?branch=master)](https://travis-ci.org/coleifer/peewee)

Peewee is a simple, small Python ORM. It provides the following:

* **Operators** - all Python operators are supported, including custom ones.
* **Models** - a simple, expresssive ORM.
* **Queries** - a clean API for generating queries.
* **Migrations** - built-in migration support that copies data.
* **Connections** - connection-management and connection pools.
* **Transactions** - transaction support and savepoints.
* **Python 2 and 3** - the same code works on Python 2 and 3.

Peewee is *intended to be lean* and *fast*, and thanks to its design is
able to take a lot of abuse.

Resources
---------

* Documentation: http://docs.peewee-orm.com/
* GitHub Issues: https://github.com/coleifer/peewee/issues
* Join the mailing list: http://groups.google.com/group/peewee-orm
* PyPi: https://pypi.python.org/pypi/peewee
* #peewee on irc.freenode.net

If you want to say "thank you" to the maintainers, you can do so here:

[![Gratipay](https://img.shields.io/gratipay/coleifer.svg)](https://gratipay.com/coleifer/)

Installation
------------

::

    pip install peewee

Example
-------

.. code:: python

    from peewee import *

    # connect to a sqlite database
    db = SqliteDatabase('peewee.db')

    # define a model
    class User(Model):
        username = CharField()
        email = CharField()
        active = BooleanField(default=True)
        created_date = DateTimeField(default=datetime.datetime.now)

        class Meta:
            database = db

    # define another model
    class Tweet(Model):
        user = ForeignKeyField(User, related_name='tweets')
        content = TextField()
        created_date = DateTimeField(default=datetime.datetime.now)

        class Meta:
            database = db

    # connect
    db.connect()

    # create tables
    db.create_tables([User, Tweet])

    # create a new user
    user = User.create(username='charlie', email='charlie@example.com')

    # create a tweet from this user
    Tweet.create(user=user, content='My first tweet!')

    # a simple query
    for tweet in Tweet.select().where(Tweet.created_date >= datetime.datetime(2012, 1, 1)):
        print(tweet.content, tweet.user.username, tweet.created_date)

    # another query -- ordering and slicing
    for tweet in Tweet.select().order_by(Tweet.created_date.desc()).limit(10):
        print(tweet.user.email, tweet.content[:50], tweet.created_date)

    # get tweets created by a user
    for tweet in user.tweets:
        print(tweet.content)

    # do a fancier count query
    active = User.select().where(User.active=True)
    print(active.count())

    # join queries
    query = (Tweet
             .select(Tweet, User)
             .join(User)
             .order_by(Tweet.created_date.desc()))

    for tweet in query:
        print(tweet.user.username, tweet.content)

You can also check out the `playhouse` module, which contains additional
features:

* `playhouse.scripts` - command-line utility (runs scripts, generates models).
* `playhouse.sqlite_ext` - additional sqlite functionality (including full-text search).
* `playhouse.postgres_ext` - additional PostgreSQL functionality.
* `playhouse.reflection` - introspect database and generate models.

If you need to generate models from an existing database, check out `pwiz
<http://docs.peewee-orm.com/en/latest/peewee/playhouse.html#module-playhouse.scripts>`_
- it's pretty awesome!

1. related project [sqlalchemy/sqlalchemy](https://github.com/sqlalchemy/sqlalchemy)
2. related project [tortoise/tortoise-orm](https://github.com/tortoise/tortoise-orm)