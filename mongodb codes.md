mydb    40.00 KiB

**DATABASE CREATED**

test> use clgdb

switched to db clgdb

**INSERT**

clgdb> db.stu.insertOne({name:"shiny",age:18,dept:"it"});

{

&#x20; acknowledged: true,

&#x20; insertedId: ObjectId('69d7c6bc9525ba265c3682d1')

}

clgdb> db.stu.insertMany(\[{name:"joel",age:15,dept:"cse"},{name:"tampu",age:22,dept:"ece"}]);

{

&#x20; acknowledged: true,

&#x20; insertedIds: {

&#x20;   '0': ObjectId('69d7c71d9525ba265c3682d2'),

&#x20;   '1': ObjectId('69d7c71d9525ba265c3682d3')

&#x20; }

}

**READ**

clgdb> db.stu.find()

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7c6bc9525ba265c3682d1'),

&#x20;   name: 'shiny',

&#x20;   age: 18,

&#x20;   dept: 'it'

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7c71d9525ba265c3682d2'),

&#x20;   name: 'joel',

&#x20;   age: 15,

&#x20;   dept: 'cse'

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7c71d9525ba265c3682d3'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'ece'

&#x20; }

]

clgdb> db.stu.find().pretty()

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7c6bc9525ba265c3682d1'),

&#x20;   name: 'shiny',

&#x20;   age: 18,

&#x20;   dept: 'it'

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7c71d9525ba265c3682d2'),

&#x20;   name: 'joel',

&#x20;   age: 15,

&#x20;   dept: 'cse'

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7c71d9525ba265c3682d3'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'ece'

&#x20; }

]

clgdb> db.stu.find({age:22})

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7c71d9525ba265c3682d3'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'ece'

&#x20; }

]

**UPDATE**

clgdb> db.stu.updateOne({name:"shiny"},{$set:{age:19}})

{

&#x20; acknowledged: true,

&#x20; insertedId: null,

&#x20; matchedCount: 1,

&#x20; modifiedCount: 1,

&#x20; upsertedCount: 0

}

clgdb> db.stu.find()

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7c6bc9525ba265c3682d1'),

&#x20;   name: 'shiny',

&#x20;   age: 19,

&#x20;   dept: 'it'

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7c71d9525ba265c3682d2'),

&#x20;   name: 'joel',

&#x20;   age: 15,

&#x20;   dept: 'cse'

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7c71d9525ba265c3682d3'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'ece'

&#x20; }

]

clgdb> db.stu.updateMany({dept:"it"},{$set:{status:"active"}})

{

&#x20; acknowledged: true,

&#x20; insertedId: null,

&#x20; matchedCount: 1,

&#x20; modifiedCount: 1,

&#x20; upsertedCount: 0

}

clgdb> db.stu.find()

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7c6bc9525ba265c3682d1'),

&#x20;   name: 'shiny',

&#x20;   age: 19,

&#x20;   dept: 'it',

&#x20;   status: 'active'

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7c71d9525ba265c3682d2'),

&#x20;   name: 'joel',

&#x20;   age: 15,

&#x20;   dept: 'cse'

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7c71d9525ba265c3682d3'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'ece'

&#x20; }

]

**DELETE**

clgdb> db.stu.deleteOne({name:"shiny"})

{ acknowledged: true, deletedCount: 1 }

clgdb> db.stu.find()

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7c71d9525ba265c3682d2'),

&#x20;   name: 'joel',

&#x20;   age: 15,

&#x20;   dept: 'cse'

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7c71d9525ba265c3682d3'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'ece'

&#x20; }

]

clgdb> db.stu.deleteMany({age:{$gt:21}})

{ acknowledged: true, deletedCount: 1 }

clgdb> db.stu.find()

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7c71d9525ba265c3682d2'),

&#x20;   name: 'joel',

&#x20;   age: 15,c

&#x20;   dept: 'cse'

&#x20; }

]

**1Q**

clgdb> db.student.insertMany(\[{name:"shiny",age:19,dept:"it",marks:95},{name:"joel",age:15,dept:"cse",marks:98},{name:"tampu",age:22,dept:"it",marks:90},{name:"abhi",age:23,dept:"ece",marks:94},{name:"mercy",age:24,dept:"cse",marks:95}])

{

&#x20; acknowledged: true,

&#x20; insertedIds: {

&#x20;   '0': ObjectId('69d7dbb99525ba265c3682d4'),

&#x20;   '1': ObjectId('69d7dbb99525ba265c3682d5'),

&#x20;   '2': ObjectId('69d7dbb99525ba265c3682d6'),

&#x20;   '3': ObjectId('69d7dbb99525ba265c3682d7'),

&#x20;   '4': ObjectId('69d7dbb99525ba265c3682d8')

&#x20; }

}

clgdb> db.studnet.find()



clgdb> db.student.find();

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d4'),

&#x20;   name: 'shiny',

&#x20;   age: 19,

&#x20;   dept: 'it',

&#x20;   marks: 95

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d5'),

&#x20;   name: 'joel',

&#x20;   age: 15,

&#x20;   dept: 'cse',

&#x20;   marks: 98

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d6'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'it',

&#x20;   marks: 90

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d7'),

&#x20;   name: 'abhi',

&#x20;   age: 23,

&#x20;   dept: 'ece',

&#x20;   marks: 94

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d8'),

&#x20;   name: 'mercy',

&#x20;   age: 24,

&#x20;   dept: 'cse',

&#x20;   marks: 95

&#x20; }

]

clgdb> db.student.get({age:{$gt:20}})

TypeError: db.student.get is not a function

clgdb> db.student.find({age:{$gt:20}})

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d6'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'it',

&#x20;   marks: 90

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d7'),

&#x20;   name: 'abhi',

&#x20;   age: 23,

&#x20;   dept: 'ece',

&#x20;   marks: 94

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d8'),

&#x20;   name: 'mercy',

&#x20;   age: 24,

&#x20;   dept: 'cse',

&#x20;   marks: 95

&#x20; }

]

clgdb> db.student.find({marks:{$gte:75}})

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d4'),

&#x20;   name: 'shiny',

&#x20;   age: 19,

&#x20;   dept: 'it',

&#x20;   marks: 95

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d5'),

&#x20;   name: 'joel',

&#x20;   age: 15,

&#x20;   dept: 'cse',

&#x20;   marks: 98

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d6'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'it',

&#x20;   marks: 90

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d7'),

&#x20;   name: 'abhi',

&#x20;   age: 23,

&#x20;   dept: 'ece',

&#x20;   marks: 94

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d8'),

&#x20;   name: 'mercy',

&#x20;   age: 24,

&#x20;   dept: 'cse',

&#x20;   marks: 95

&#x20; }

]

**2Q**

**//AND**

clgdb> db.student.find({dept:"it",marks:{$gt:80}})

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d4'),

&#x20;   name: 'shiny',

&#x20;   age: 19,

&#x20;   dept: 'it',

&#x20;   marks: 95

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d6'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'it',

&#x20;   marks: 90

&#x20; }

]

**//OR**

clgdb>  db.student.find({$or:\[{dept:"it"},{marks:{$lt:50}}]})

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d4'),

&#x20;   name: 'shiny',

&#x20;   age: 19,

&#x20;   dept: 'it',

&#x20;   marks: 95

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d6'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'it',

&#x20;   marks: 90

&#x20; }

]

**3Q**

clgdb> db.student.find({},{name:1,marks:1,\_id:0})

\[

&#x20; { name: 'shiny', marks: 95 },

&#x20; { name: 'joel', marks: 98 },

&#x20; { name: 'tampu', marks: 90 },

&#x20; { name: 'abhi', marks: 94 },

&#x20; { name: 'mercy', marks: 95 }

]

**4Q**

clgdb> db.student.find().sort({marks:-1}).limit(3)

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d5'),

&#x20;   name: 'joel',

&#x20;   age: 15,

&#x20;   dept: 'cse',

&#x20;   marks: 98

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d8'),

&#x20;   name: 'mercy',

&#x20;   age: 24,

&#x20;   dept: 'cse',

&#x20;   marks: 95

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d4'),

&#x20;   name: 'shiny',

&#x20;   age: 19,

&#x20;   dept: 'it',

&#x20;   marks: 95

&#x20; }

]

**5Q//regular expression//starting letter**

clgdb> db.student.find({name:{$regex:"^s"}})

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d4'),

&#x20;   name: 'shiny',

&#x20;   age: 19,

&#x20;   dept: 'it',

&#x20;   marks: 95

&#x20; }

]

**6Q**

db.student.find({marks:{$gte:60,$lte:90},dept:{$ne:"ece"}})

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d6'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'it',

&#x20;   marks: 90

&#x20; }

]

**7Q**

clgdb> db.student.updateMany({marks:{$lt:50}},{$inc:{marks:5}})

{

&#x20; acknowledged: true,

&#x20; insertedId: null,

&#x20; matchedCount: 0,

&#x20; modifiedCount: 0,

&#x20; upsertedCount: 0

}

clgdb> db.student.find()

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d4'),

&#x20;   name: 'shiny',

&#x20;   age: 19,

&#x20;   dept: 'it',

&#x20;   marks: 95

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d5'),

&#x20;   name: 'joel',

&#x20;   age: 15,

&#x20;   dept: 'cse',

&#x20;   marks: 98

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d6'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'it',

&#x20;   marks: 90

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d7'),

&#x20;   name: 'abhi',

&#x20;   age: 23,

&#x20;   dept: 'ece',

&#x20;   marks: 94

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d8'),

&#x20;   name: 'mercy',

&#x20;   age: 24,

&#x20;   dept: 'cse',

&#x20;   marks: 95

&#x20; }

]

**////////**

clgdb> db.student.updateMany({marks:{$gt:95}},{$inc:{marksmarks:2}})

{

&#x20; acknowledged: true,

&#x20; insertedId: null,

&#x20; matchedCount: 1,

&#x20; modifiedCount: 1,

&#x20; upsertedCount: 0

}

clgdb> db.student.find()

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d4'),

&#x20;   name: 'shiny',

&#x20;   age: 19,

&#x20;   dept: 'it',

&#x20;   marks: 95

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d5'),

&#x20;   name: 'joel',

&#x20;   age: 15,

&#x20;   dept: 'cse',

&#x20;   marks: 100

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d6'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'it',

&#x20;   marks: 90

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d7'),

&#x20;   name: 'abhi',

&#x20;   age: 23,

&#x20;   dept: 'ece',

&#x20;   marks: 94

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d8'),

&#x20;   name: 'mercy',

&#x20;   age: 24,

&#x20;   dept: 'cse',

&#x20;   marks: 95

&#x20; }

]

**8Q**

clgdb> db.student.updateMany({dept:"it"},{$set:{status:"active",semester:2}})

{

&#x20; acknowledged: true,

&#x20; insertedId: null,

&#x20; matchedCount: 2,

&#x20; modifiedCount: 2,

&#x20; upsertedCount: 0

}

clgdb> db.student.find()

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d4'),

&#x20;   name: 'shiny',

&#x20;   age: 19,

&#x20;   dept: 'it',

&#x20;   marks: 95,

&#x20;   semester: 2,

&#x20;   status: 'active'

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d5'),

&#x20;   name: 'joel',

&#x20;   age: 15,

&#x20;   dept: 'cse',

&#x20;   marks: 100

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d6'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'it',

&#x20;   marks: 90,

&#x20;   semester: 2,

&#x20;   status: 'active'

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d7'),

&#x20;   name: 'abhi',

&#x20;   age: 23,

&#x20;   dept: 'ece',

&#x20;   marks: 94

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d8'),

&#x20;   name: 'mercy',

&#x20;   age: 24,

&#x20;   dept: 'cse',

&#x20;   marks: 95

&#x20; }

]

**9Q//oka name filter ki//inko name update ki**

clgdb> db.student.replaceOne({name:"shiny"},{name:"jannu shiny",age:19,dept:"inf",marks:98})

{

&#x20; acknowledged: true,

&#x20; insertedId: null,

&#x20; matchedCount: 1,

&#x20; modifiedCount: 1,

&#x20; upsertedCount: 0

}

clgdb> db.student.find()

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d4'),

&#x20;   name: 'jannu shiny',

&#x20;   age: 19,

&#x20;   dept: 'inf',

&#x20;   marks: 98

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d5'),

&#x20;   name: 'joel',

&#x20;   age: 15,

&#x20;   dept: 'cse',

&#x20;   marks: 100

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d6'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'it',

&#x20;   marks: 90,

&#x20;   semester: 2,

&#x20;   status: 'active'

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d7'),

&#x20;   name: 'abhi',

&#x20;   age: 23,

&#x20;   dept: 'ece',

&#x20;   marks: 94

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d8'),

&#x20;   name: 'mercy',

&#x20;   age: 24,

&#x20;   dept: 'cse',

&#x20;   marks: 95

&#x20; }

]

**10Q//upsert....update and insert ., if exist then update if not insert**

clgdb> db.student.updateOne({name:"leo"},{$set:{age:5,dept:"eee",marks:96}},{upsert:true})

{

&#x20; acknowledged: true,

&#x20; insertedId: ObjectId('69d7ea02371209fb656c7710'),

&#x20; matchedCount: 0,

&#x20; modifiedCount: 0,

&#x20; upsertedCount: 1

}

clgdb> db.student.find()

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d4'),

&#x20;   name: 'jannu shiny',

&#x20;   age: 19,

&#x20;   dept: 'inf',

&#x20;   marks: 98

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d5'),

&#x20;   name: 'joel',

&#x20;   age: 15,

&#x20;   dept: 'cse',

&#x20;   marks: 100

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d6'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'it',

&#x20;   marks: 90,

&#x20;   semester: 2,

&#x20;   status: 'active'

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d7'),

&#x20;   name: 'abhi',

&#x20;   age: 23,

&#x20;   dept: 'ece',

&#x20;   marks: 94

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d8'),

&#x20;   name: 'mercy',

&#x20;   age: 24,

&#x20;   dept: 'cse',

&#x20;   marks: 95

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7ea02371209fb656c7710'),

&#x20;   name: 'leo',

&#x20;   age: 5,

&#x20;   dept: 'eee',

&#x20;   marks: 96

&#x20; }

]

**//////diff btw set and replace**

**$set → ✏️ edit few lines in a notebook**

**replaceOne → 📄 tear page and write new one**

**11Q**

clgdb> db.student.updateMany({},{$unset:{status:""}})

{

&#x20; acknowledged: true,

&#x20; insertedId: null,

&#x20; matchedCount: 6,

&#x20; modifiedCount: 1,

&#x20; upsertedCount: 0

}

clgdb> db.student.find()

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d4'),

&#x20;   name: 'jannu shiny',

&#x20;   age: 19,

&#x20;   dept: 'inf',

&#x20;   marks: 98

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d5'),

&#x20;   name: 'joel',

&#x20;   age: 15,

&#x20;   dept: 'cse',

&#x20;   marks: 100

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d6'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'it',

&#x20;   marks: 90,

&#x20;   semester: 2

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d7'),

&#x20;   name: 'abhi',

&#x20;   age: 23,

&#x20;   dept: 'ece',

&#x20;   marks: 94

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d8'),

&#x20;   name: 'mercy',

&#x20;   age: 24,

&#x20;   dept: 'cse',

&#x20;   marks: 95

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7ea02371209fb656c7710'),

&#x20;   name: 'leo',

&#x20;   age: 5,

&#x20;   dept: 'eee',

&#x20;   marks: 96

&#x20; }

]

**///{}---apply to whole document**

**///$unset---it removes only that particular thing that is written inside**

**///delete---removes entire document**

**12Q**

&#x20;db.student.updateOne({name:"jannu shiny"},{$push:{hobby:"cricket"}})

{

&#x20; acknowledged: true,

&#x20; insertedId: null,

&#x20; matchedCount: 1,

&#x20; modifiedCount: 1,

&#x20; upsertedCount: 0

}

clgdb> db.student.find()

\[

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d4'),

&#x20;   name: 'jannu shiny',

&#x20;   age: 19,

&#x20;   dept: 'inf',

&#x20;   marks: 98,

&#x20;   hobby: \[ 'cricket' ]

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d5'),

&#x20;   name: 'joel',

&#x20;   age: 15,

&#x20;   dept: 'cse',

&#x20;   marks: 100

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d6'),

&#x20;   name: 'tampu',

&#x20;   age: 22,

&#x20;   dept: 'it',

&#x20;   marks: 90,

&#x20;   semester: 2

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d7'),

&#x20;   name: 'abhi',

&#x20;   age: 23,

&#x20;   dept: 'ece',

&#x20;   marks: 94

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7dbb99525ba265c3682d8'),

&#x20;   name: 'mercy',

&#x20;   age: 24,

&#x20;   dept: 'cse',

&#x20;   marks: 95

&#x20; },

&#x20; {

&#x20;   \_id: ObjectId('69d7ea02371209fb656c7710'),

&#x20;   name: 'leo',

&#x20;   age: 5,

&#x20;   dept: 'eee',

&#x20;   marks: 96

&#x20; }

]







mongod --port 27017 --dbpath data1 --replSet rs0

mongod --port 27018 --dbpath data2 --replSet rs0

&#x20;mongod --port 27019 --dbpath data3 --replSet rs0

mongosh --port 27017

rs.initiate({\_id:"rs0",members:\[{\_id:0,host:"localhost:27017"},{\_id:1,host:"localhost:27018"},{\_id:2,host:"localhost:27019"}]})

