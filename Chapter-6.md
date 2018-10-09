### Section 6.1.1

##### 1) Rails uses a file called schema.rb in the db/ directory to keep track of the structure of the database (called the schema, hence the filename). Examine your local copy of db/schema.rb and compare its contents to the migration code in Listing 6.2.

It's quite similar, but the definition of timestamps are splitted, and the column names are strings instead of symbols like in the migration file.

##### 2) Most migrations (including all the ones in this tutorial) are reversible, which means we can “migrate down” and undo them with a single command, called db:rollback:
 
 `$ rails db:rollback`
 
 After running this command, examine db/schema.rb to confirm that the rollback was successful. (See Box 3.1 for another technique useful for reversing migrations.) Under the hood, this command executes the drop_table command to remove the users table from the database. The reason this works is that the change method knows that drop_table is the inverse of create_table, which means that the rollback migration can be easily inferred. In the case of an irreversible migration, such as one to remove a database column, it is necessary to define separate up and down methods in place of the single change method. Read about migrations in the Rails Guides for more information.
 
 `rails db:rollback`
 ```
 == 20180929114159 CreateUsers: reverting ======================================
 -- drop_table(:users)
    -> 0.0008s
 == 20180929114159 CreateUsers: reverted (0.0040s) =============================
 ```

It's empty, there is no more command to create the users table.

##### 3) Re-run the migration by executing rails db:migrate again. Confirm that the contents of db/schema.rb have been restored.

`rails db:migrate`
```
== 20180929114159 CreateUsers: migrating ======================================
-- create_table(:users)
   -> 0.0010s
== 20180929114159 CreateUsers: migrated (0.0011s) =============================
```

`db/schema.rb`

```
  ...

  create_table "users", force: :cascade do |t|
    t.string "name"
    t.string "email"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
  end
  
  ...
```


### Section 6.1.2

##### 1) In a Rails console, use the technique from Section 4.4.4 to confirm that User.new is of class User and inherits from ApplicationRecord.

`rails console`

```
2.5.1 :001 > user = User.new
 => #<User id: nil, name: nil, email: nil, created_at: nil, updated_at: nil> 
2.5.1 :002 > user.class.superclass
 => ApplicationRecord(abstract)
```

##### 2) Confirm that ApplicationRecord inherits from ActiveRecord::Base.

```
2.5.1 :003 > user.class.superclass.superclass
 => ActiveRecord::Base 
```

### Section 6.1.3

##### 1) Confirm that user.name and user.email are of class String.

```
2.5.1 :001 > foo = User.create(name: "Foo", email: "foo@bar.com")
   (0.1ms)  SAVEPOINT active_record_1
  SQL (0.2ms)  INSERT INTO "users" ("name", "email", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["name", "Foo"], ["email", "foo@bar.com"], ["created_at", "2018-10-09 22:59:22.715432"], ["updated_at", "2018-10-09 22:59:22.715432"]]
   (0.1ms)  RELEASE SAVEPOINT active_record_1
 => #<User id: 1, name: "Foo", email: "foo@bar.com", created_at: "2018-10-09 22:59:22", updated_at: "2018-10-09 22:59:22"> 
2.5.1 :002 > foo.name.class
 => String 
2.5.1 :003 > foo.email.class
 => String 
```

##### 2) Of what class are the created_at and updated_at attributes?

```
2.5.1 :004 > foo.created_at.class
 => ActiveSupport::TimeWithZone 
2.5.1 :005 > foo.updated_at.class
 => ActiveSupport::TimeWithZone 
```

### Section 6.1.4

##### 1)











































