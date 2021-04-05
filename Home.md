<div align="center">

# bxd

<img src="https://user-images.githubusercontent.com/26512984/113550066-6b21bd00-962d-11eb-8e27-835d543199fe.png" width="250">

Boxdb is a promise-based browser ORM for [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) - WIP..

</div>

## Table of Contents

- [BoxDB](#boxdb)
  - [BoxDB.Types](#boxdbtypes) `static`
  - [BoxDB.Range](#boxdbrange) `static`
  - [BoxDB.Order](#boxdborder) `static`
  - [BoxDB.interrupt](#boxdbinterrupt) `static`
  - [BoxDB.model](#boxdbmodel)
  - [BoxDB.open()](#boxdbopen)
  - [BoxDB.transaction](#boxtransaction)
- [BoxScheme](#boxscheme)
- [BoxOption](#boxoption)
- [BoxModel](#boxmodel)
  - [BoxModel.getName()](#boxmodelgetname)
  - [BoxModel.getVersion()](#boxmodelgetversion)
  - [BoxModel.add(value[, key])](#boxmodeladd)
  - [BoxModel.get(key)](#boxmodelget)
  - [BoxModel.put(value[, key])](#boxmodelput)
  - [BoxModel.delete(key)](#boxmodeldelete)
  - [BoxModel.find([filter])](#boxmodelfind)
  - [BoxModel.clear()](#boxmodelclear)
  - [BoxModel.$add(value[, key])](#box$add)
  - [BoxModel.$put(value[, key])](#box$put)
  - [BoxModel.$delete(key)](#box$delete)
  - [BoxModel.$find(value[, key])](#box$find)
- [BoxCursorHandler](#boxcursorhandler)
  - [BoxCursorHandler.get()](#boxcursorhandlerget)
  - [BoxCursorHandler.update(value)](#boxcursorhandlerupdate)
  - [BoxCursorHandler.delete()](#boxcursorhandlerdelete)
- [BoxCursorTask](#boxcursortask)
  - [BoxCursorTask.update()](#boxcursortaskupdate)
  - [Boxcursortask.delete()](#boxcursortaskdelete)
- [BoxData](#boxdata)
- [Examples](#examples)
  - [Basic](#basic)
  - [Transaction](#transaction)

## Documentation

> All of features follows IndexedDB mechanism

- References: [w3c](https://w3c.github.io/IndexedDB), [MDN](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)

### BoxDB

> The BoxDB class for IndexedDB and object stores management

```javascript
const box = new BoxDB(databaseName, version);
```

Parameters

- **databaseName**: `string`
  - Name of the database
- **version**: `number`
  - Version to open the database with

Properties

- [BoxDB.Types](#boxdbtypes) `static`
- **databaseName**: `string`
  - Database name
- **version**: `number`
  - Database version
- **ready**: `boolean`
  - Database ready status

Methods

- [BoxDB.interrupt](#boxdbinterrupt) `static`
- [model()](#boxdbmodel)
- [open()](#boxdbopen)
- [transaction()](#boxdbtransaction)

#### BoxDB.Types

> The BoxDB.Types is constant value to specify model data type

```javascript
BoxDB.Types;

// Properties
BoxDB.Types.BOOLEAN;
BoxDB.Types.NUMBER;
BoxDB.Types.STRING;
BoxDB.Types.DATE;
BoxDB.Types.ARRAY;
BoxDB.Types.OBJECT;
BoxDB.Types.REGEXP;
BoxDB.Types.FILE;
BoxDB.Types.BLOB;
BoxDB.Types.ANY;
```

Properties

- **BoxDB.Types.BOOLEAN**: for [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) value
- **BoxDB.Types.NUMBER**: for [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) value
- **BoxDB.Types.STRING**: for [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) value
- **BoxDB.Types.DATE**: for [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) value
- **BoxDB.Types.ARRAY**: for [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) value
- **BoxDB.Types.OBJECT**: for [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) value
- **BoxDB.Types.REGEXP**: for [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) value
- **BoxDB.Types.FILE**: for [File](https://developer.mozilla.org/en-US/docs/Web/API/File) value
- **BoxDB.Types.BLOB**: for [Blob](https://developer.mozilla.org/en-US/docs/Web/API/Blob) value
- **BoxDB.Types.ANY**: for _any_ value (Skip type checking)


#### BoxDB.Range

> WIP


#### BoxDB.Order

> WIP


#### BoxDB.interrupt()

> The interrupt() method returns a [TransactionTask](#transactiontask) to abort transaction

```javascript
BoxDB.interrupt(); // TransactionTask

// Usage
box.transaction([
  Task_1,
  Task_2,
  BoxDB.interrupt(),
  Task_3
]);
```

#### BoxDB.model()

> The model() method of the BoxDB interface returns new model based on scheme

```javascript
box.model(name, scheme[, options]);
```

Parameters

- **storeName**: `string`
  - Name of the object store
- **scheme**: [BoxScheme](#boxscheme)
  - Data scheme of the data to store
- **options**: [BoxOption](#boxoption) (`optional`)
  - Object store options

Return value

- **[BoxModel](#boxmodel)**

#### BoxDB.open()

> The `open()` method of the BoxDB interface open idb and create/update/delete object store based on registered models

```javascript
box.open();
```

Return value

- **Promise<[Event](https://developer.mozilla.org/en-us/docs/Web/API/Event)>**

#### BoxDB.transaction()

> WIP...

Parameters

- **tasks**: [TransactionTask](#transactiontask)[]
  - Transaction tasks

Return value

- **[BoxModel](#boxmodel)**

### BoxScheme

> The `BoxScheme` is definition object for field name and data type and key/index options mapping

```typescript
interface BoxScheme {
  [field: string]: ConfiguredType | BoxDataTypes;
}

// BoxDB.Types
export enum BoxDataTypes {
  BOOLEAN = 'boolean',
  NUMBER = 'number',
  STRING = 'string',
  DATE = 'date',
  ARRAY = 'array',
  OBJECT = 'object',
  REGEXP = 'regexp',
  FILE = 'file',
  BLOB = 'blob',
  ANY = 'any',
}

type ConfiguredType = {
  type: BoxDataTypes;
  key?: boolean;
  index?: boolean;
  unique?: boolean;
};
```

```javascript
// Example
const scheme = {
  // Method 1. Define in detail
  name: {
    type: BoxDB.Types.STRING,
    index: true,
    unique: true,
  },
  // Method 2. Only type (No key, No index)
  age: BoxDB.Types.NUMBER,
};
```

Options

- **type**: [BoxDB.Types](#boxdbtypes)
  - Type of this property (used by type checking)
- **key**: `boolean` (`optional`)
  - Set this property as [out-of-line key](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Basic_Concepts_Behind_IndexedDB#gloss_outofline_key)
  - Can not change out-of-line key after versions of this model
    - **_If you want change, create new model after drop_** (define model with `force` option)
- **index**: `boolean` (`optional`)
  - [Create](https://developer.mozilla.org/en-US/docs/Web/API/IDBObjectStore/createIndex) or [delete](https://developer.mozilla.org/en-US/docs/Web/API/IDBObjectStore/deleteIndex) index for this property
  - If you want search this property values by index, must enable
- **unique**: `boolean` (`optional`)
  - Add [unique constraint](https://developer.mozilla.org/en-US/docs/Web/API/IDBObjectStore/createIndex#parameters) to this property's index
    - **_`index` option required_**

### BoxOption

> Object store options

```typescript
interface BoxOption {
  autoIncrement?: boolean;
}
```

- **autoIncrement**: `boolean` (default: `false`)
  - Use [in-line key](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Basic_Concepts_Behind_IndexedDB#gloss_inline_key) for this object store
  - For [autoIncrement](https://developer.mozilla.org/en-US/docs/Web/API/IDBObjectStore/autoIncrement) flag
- **force**: `boolean` (default: `false`)
  - Force update when version update (drop and recreate)

### BoxData

> Type of object based on model's [BoxScheme](#boxscheme)

```typescript
// Sample model
const User = box.model('user', {
  _id: {
    type: BoxDB.Types.NUMBER,
    key: true,
  }
  name: {
    type: BoxDB.Types.STRING,
    index: true,
  }
  age: BoxDB.Types.NUMBER,
  email: {
    type: BoxDB.Types.STRING,
    index: true,
    unique: true
  }
});

// User model based BoxData will be inferenced like this
type BoxData = {
  _id: number
  name: string,
  age: number,
  email: string
}

// Sample data
const data = {
  _id: 1,
  name: 'Tom',
  age: 12,
  email: 'tom@host.com'
};
```

### BoxModel

> The BoxModel object can be control specified object store or use as value

```javascript
const User = box.model('user', {
  _id: {
    type: BoxDB.Types.NUMBER,
    key: true,
  }
  name: {
    type: BoxDB.Types.STRING,
    index: true,
  }
  age: BoxDB.Types.NUMBER,
  email: BoxDB.Types.STRING
});

// Model as constructor
new User();

// Model methods for single transactions
User.get(key);
User.put(value, key);
User.delete(key);
User.clear();
User.drop();
User.find(filters).get(order, limit);
User.find(filters).update(value);
User.find(filters).delete();

// Returns TransactionTask for BoxDB.transaction()
User.$get(key);
User.$put(key, value);
User.$delete(key);
User.$find(filters).update(value);
User.$find(filters).delete();
```

Parameters

- **storeName**: `string`
  - Name of the object store
- **scheme**: [BoxScheme](#boxscheme)
  - Data scheme of the data to store
- **options**: [BoxOption](#boxoption) (`optional`)
  - Object store options

Methods

- BoxModel.getName(): Returns object store name
- BoxModel.getVersion(): Returns target database version
- BoxModel.add(value, key): Add record to object store
- BoxModel.get(key): Get record from object store
- BoxModel.put(value[, key]): Put record to object store
- BoxModel.delete(key): Delete record from object store
- BoxModel.clear(key): Clear all records from object store
- BoxModel.drop(key): Drop the object store
- BoxModel.find([, filters]): Returns `BoxCursorHandler`, Transaction by [cursor](https://developer.mozilla.org/en-US/docs/Web/API/IDBCursor)
  - find().get(): Get all of records
  - find().update(value): Update records
  - find().delete(): Delete records
- [BoxModel.$add()](#box$add)
- [BoxModel.$put()](#box$put)
- [BoxModel.$delete()](#box$delete)
- [BoxModel.$find()](#box$find)

#### BoxModel.getName()

> The `getName()` methods returns current object store name

```javascript
Model.getName();
```

Return value

- **string**

#### BoxModel.getVersion()

> The `getVersion()` methods returns target version of database

```javascript
Model.getVersion();
```

Return value

- **number**

#### BoxModel.add()

> The `add()` method of the BoxModel inteface validate data and store to object store

```javascript
Model.add(value[, key]);
Model.add({ id: 1, name: 'Tom', age: 15 });
```

Parameters

- **value**: [BoxData](#boxdata)
  - The value to be stored.
- **key**: [IDBValidKey](https://microsoft.github.io/PowerBI-JavaScript/modules/_node_modules_typedoc_node_modules_typescript_lib_lib_dom_d_.html#idbvalidkey) (`optional`)
  - The key to use to identify the record. If unspecified, it results to null.
  - Using this parameter when model defined with `autoIncrement` option.

Return value

- **Promise<void>**

#### BoxModel.get()

> The `get()` method of the BoxModel inteface returns an specific record data from object store

```javascript
Model.get(key);
```

Parameters

- **key**: [IDBValidKey](https://microsoft.github.io/PowerBI-JavaScript/modules/_node_modules_typedoc_node_modules_typescript_lib_lib_dom_d_.html#idbvalidkey)
  - The key or key range that identifies the record to be retrieved.

Return value

- **Promise<[BoxData](#boxdata)>**

#### BoxModel.put()

> The `put()` method of the BoxModel inteface updates a given record in a database, or inserts a new record if the given item does not already exist.

```javascript
Model.put(value[, key]);
```

Parameters

- **value**: [BoxData](#boxdata)
  - The item you wish to update (or insert).
- **key**: [IDBValidKey](https://microsoft.github.io/PowerBI-JavaScript/modules/_node_modules_typedoc_node_modules_typescript_lib_lib_dom_d_.html#idbvalidkey) (`optional`)
  - The key that identifies the record to be updated.
  - Using this parameter when model defined with `autoIncrement` option.

Return value

- **Promise<void>**

#### BoxModel.delete()

> The `delete()` method of the BoxModel inteface deletes target record

```javascript
Model.delete(key);
```

Parameters

- **key**: [IDBValidKey](https://microsoft.github.io/PowerBI-JavaScript/modules/_node_modules_typedoc_node_modules_typescript_lib_lib_dom_d_.html#idbvalidkey)
  - The key that identifies the record to be deleted.

Return value

- **Promise<void>**

#### BoxModel.find()

> The `find()` method of the BoxModel inteface filters records and get/updates/deletes record using [IDBCursor](https://developer.mozilla.org/en-US/docs/Web/API/IDBCursor)

```javascript
Model.find(filter);
```

Parameters

- **filter**: [CursorQuery](#cursorquery)
  - For filters records

Return value

- **[BoxCursorHandler](#boxcursorhandler)**

#### BoxModel.clear()

> WIP...

#### BoxModel.$add()

> WIP

#### BoxModel.$put()

> WIP

#### BoxModel.$delete()

> WIP

#### BoxModel.$find()

> WIP

### CursorQuery

> WIP

### BoxCursorHandler

> Data transaction with [cursor](https://developer.mozilla.org/en-US/docs/Web/API/IDBCursor)

```typescript
interface BoxCursorHandler<S extends BoxScheme> {
  get(order?: IDBCursorDirection, limit?: number): Promise<BoxData<S>[]>;
  update(value: OptionalBoxData<S>): Promise<void>;
  delete(): Promise<void>;
}

// Using cursor
Model.find().get(order, limit);
Model.find().update(value);
Model.find().delete();
```

Methods

- [BoxCursorHandler.get()](#boxcursorhandlerget)
- [BoxCursorHandler.update()](#boxcursorhandlerupdate)
- [BoxCursorHandler.delete()](#boxcursorhandlerdelete)

#### BoxCursorHandler.get()

> WIP

#### BoxCursorHandler.update()

> WIP

#### BoxCursorHandler.delete()

> WIP

### BoxCursorTask

> Data transaction with [cursor](https://developer.mozilla.org/en-US/docs/Web/API/IDBCursor)

```typescript
interface BoxCursorTask<S extends BoxScheme> {
  update(value: OptionalBoxData<S>): TransactionTask;
  delete(): TransactionTask;
}

// Using cursor
Model.$find().update(value);
Model.$find().delete();
```

Methods

- [BoxCursorTask.update()](#boxcursortaskupdate)
- [BoxCursorTask.delete()](#boxcursortaskdelete)

#### BoxCursorTask.update()

> WIP

#### BoxCursorTask.delete()

> WIP

---

## Examples

- Create `BoxDB` instance.
- Define object store and data scheme as model
- `BoxDB.open()` to open IDB
  - **WARNING**: Can not create/update/drop model after `BoxDB.open()`
- Do transactions task via Models!

### Basic

> WIP

### Transaction

> WIP

#### Prepare a database

```javascript
// 1. Create new BoxDB instance
const box = new BoxDB('bank', 1);
```

#### Create models

```javascript
const User = box.model('user', {
  _id: {
    type: BoxDB.Types.NUMBER,
    key: true,
  },
  name: {
    type: BoxDB.Types.STRING,
    index: true,
  },
  amount: BoxDB.Types.NUMBER,
});

const History = box.model(
  'history',
  {
    fromUser: {
      type: BoxDB.Types.STRING,
      index: true,
    },
    toUser: {
      type: BoxDB.Types.STRING,
      index: true,
    },
    datetime: BoxDB.Types.DATE,
  },
  { autoIncrement: true },
);
```

#### Apply all registred models into IDB

```javascript
await box.open(); // will create registered `user`, `post` object store
```

#### Data CRUD

- Create

```javascript
// Method 1. Create empty data
const user1 = new User();
user1._id = 1;
user1.name = 'Emma';
user1.amount = 150;

// Method 2. Create data with initial value
const user2 = new User({
  _id: 2,
  name: 'Tom',
  amount: 50,
});

const user3 = new User({
  _id: 3,
  name: 'Unknown',
  amount: 0,
});

// Save data into `user` object store
await User.add(user1);
await User.add(user2);
await User.add(user3);
```

- Read

```javascript
// Find data with a keyPath value of 1
const result = await User.get(1);

result; // { _id: 1, name: 'Emma', amount: 150 }
```

- Update

```javascript
const result = await User.get(1);

// Update name field value (Emma to Jessica)
await User.put({
  ...result,
  name: 'Jessica',
});
```

- Delete

```javascript
// Delete data with a keyPath value of 3 (unknown user will be deleted)
await User.delete(3);
```

- Transaction

```javascript
// Situation: Jessica sends $30 to Tom
const fromUser = await User.get(1); // Jessica
const toUser = await User.get(2); // Tom
const transactionAmount = 30;

// Resolve when all of tasks is done
// If any of the tasks fail, the transaction is aborted.
await box.transaction([
  User.task.put({
    ...fromUser,
    amount: fromUser.amount - transactionAmount,
  }),
  User.task.put({
    ...toUser,
    amount: toUser.amount + transactionAmount,
  }),
  History.task.add({
    fromUser: fromUser._id,
    toUser: toUser._id,
    datetime: new Date(),
  }),
]);

// Jessica: $120, Tom: $80
```

- Abort transaction

```javascript
await box.transaction([
  AnyTask_1,
  AnyTask_2,
  BoxDB.interrupt(), // This transaction will be aborted
  AnyTask_3,
]);

// AnyTask_1, AnyTask_2, AnyTask_3 task not applied
// Rollback to before transaction
```
