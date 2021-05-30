<div align="center">

# bxd

<img src="https://user-images.githubusercontent.com/26512984/113550066-6b21bd00-962d-11eb-8e27-835d543199fe.png" width="250">

Boxdb is a promise-based browser ORM for [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) - WIP..

</div>

> !!! DO NOT REFERENCE THIS CONTENT !!!

> 🚨 Need update document contents. Wait for update.

> This document will be updated in stable release (v1.0.0)

👉 [Check browser supports](https://leegeunhyeok.github.io/bxd/demo)

## Table of Contents

- [BoxDB](#boxdb)
  - [BoxDB.Types](#boxdbtypes) `static`
  - [BoxDB.Range](#boxdbrange) `static`
  - [BoxDB.Order](#boxdborder) `static`
  - [BoxDB.interrupt()](#boxdbinterrupt) `static`
  - [BoxDB.box(name, schema[, options])](#boxdbbox)
  - [BoxDB.open(name, version)](#boxdbopen)
  - [BoxDB.transaction(..tasks)](#boxtransaction)
- [TransactionTask](#transactiontask)
- [BoxOptions](#boxoptions)
- [BoxScheme](#boxscheme)
- [BoxData](#boxdata)
- [Box](#box)
  - [Box.getName()](#boxgetname)
  - [Box.getVersion()](#boxgetversion)
  - [Box.add(value[, key])](#boxadd)
  - [Box.get(key)](#boxget)
  - [Box.put(value[, key])](#boxput)
  - [Box.delete(key)](#boxdelete)
  - [Box.find(...filters)](#boxfind)
  - [Box.query(range)](#boxquery)
  - [Box.clear()](#boxclear)
  - [Box.$add(value[, key])](#box$add)
  - [Box.$put(value[, key])](#box$put)
  - [Box.$delete(key)](#box$delete)
  - [Box.$find(...filters)](#box$find)
- [BoxCursorHandler](#boxcursorhandler)
  - [BoxCursorHandler.get([, order, limit])](#boxcursorhandlerget)
  - [BoxCursorHandler.update(updateValue)](#boxcursorhandlerupdate)
  - [BoxCursorHandler.delete()](#boxcursorhandlerdelete)
- [BoxCursorTask](#boxcursortask)
  - [BoxCursorTask.update(updateValue)](#boxcursortaskupdate)
  - [Boxcursortask.delete()](#boxcursortaskdelete)

## Documentation

> All of features follows IndexedDB mechanism

- References: [w3c](https://w3c.github.io/IndexedDB), [MDN](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)

### BoxDB

> The BoxDB class for IndexedDB and object stores management

```javascript
const db = new BoxDB(databaseName, version);
```

Parameters

- **databaseName**: `string`
  - Name of the database
- **version**: `number`
  - Version to open the database with

Properties

- [BoxDB.Types](#boxdbtypes) `static`
- [BoxDB.Range](#boxdbrange) `static`
- [BoxDB.Order](#boxdborder) `static`
- **databaseName**: `string`
  - Database name
- **version**: `number`
  - Database version
- **ready**: `boolean`
  - Database ready status

Methods

- [BoxDB.interrupt](#boxdbinterrupt) `static`
- [box()](#box)
- [open()](#boxdbopen)
- [transaction()](#boxdbtransaction)

#### BoxDB.Types

> The `BoxDB.Types` is constant value to specify model data type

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

> The `BoxDB.Range` is set of methods to create [IDBKeyRange](https://developer.mozilla.org/en-US/docs/Web/API/IDBKeyRange)

```javascript
BoxDB.Range;

// Properties
BoxDB.Range.equal(x);
BoxDB.Range.upper(x[, open]);
BoxDB.Range.lower(x[, open]);
BoxDB.Range.bound(x, y[, lowerOpen, upperOpen]);
```

Methods

- **BoxDB.Range.equal**: returns a new key range containing a single value.
  - Using [IDBKeyRange.only](https://developer.mozilla.org/en-US/docs/Web/API/IDBKeyRange/only)
  - Returns: [IDBKeyRange](https://developer.mozilla.org/en-US/docs/Web/API/IDBKeyRange)
- **BoxDB.Range.upper**: returns a new upper-bound key range
  - Using [IDBKeyRange.upperBound](https://developer.mozilla.org/en-US/docs/Web/API/IDBKeyRange/upperBound)
  - Returns: [IDBKeyRange](https://developer.mozilla.org/en-US/docs/Web/API/IDBKeyRange)
- **BoxDB.Range.lower**: returns a new key range with only a lower bound.
  - Using [IDBKeyRange.lowerBound](https://developer.mozilla.org/en-US/docs/Web/API/IDBKeyRange/lowerBound)
  - Returns: [IDBKeyRange](https://developer.mozilla.org/en-US/docs/Web/API/IDBKeyRange)
- **BoxDB.Range.bound**: returns a new key range with the specified upper and lower bounds
  - Using [IDBKeyRange.bound](https://developer.mozilla.org/en-US/docs/Web/API/IDBKeyRange/bound)
  - Returns: [IDBKeyRange](https://developer.mozilla.org/en-US/docs/Web/API/IDBKeyRange)

#### BoxDB.Order

> The `BoxDB.Order` is a set of [IDBCursor.direction](https://developer.mozilla.org/en-US/docs/Web/API/IDBCursor/direction)

```javascript
BoxDB.Order;

BoxDB.Order.ASC; // 'next'
BoxDB.Order.ASC_UNIQUE; // 'nextunique'
BoxDB.Order.DESC; // 'prev'
BoxDB.Order.DESC_UNIQUE; // 'prevunique'
```

- **BoxDB.Order.ASC**: for using [IDBCursor](https://developer.mozilla.org/en-US/docs/Web/API/IDBCursor) with `next` direction
- **BoxDB.Order.ASC_UNIQUE**: for using [IDBCursor](https://developer.mozilla.org/en-US/docs/Web/API/IDBCursor) with `nextunique` direction
- **BoxDB.Order.DESC**: for using [IDBCursor](https://developer.mozilla.org/en-US/docs/Web/API/IDBCursor) with `prev` direction
- **BoxDB.Order.DESC_UNIQUE**: for using [IDBCursor](https://developer.mozilla.org/en-US/docs/Web/API/IDBCursor) with `prevunique` direction

#### BoxDB.interrupt()

> The interrupt() method returns a [TransactionTask](#transactiontask) to abort transaction

```javascript
BoxDB.interrupt(); // TransactionTask

// Usage
db.transaction([Task_1, Task_2, BoxDB.interrupt(), Task_3]);
```

#### BoxDB.box()

> The box() method of the BoxDB interface returns new model based on scheme

```javascript
db.box(name, scheme[, options]);
```

Parameters

- **storeName**: `string`
  - Name of the object store
- **scheme**: [BoxScheme](#boxscheme)
  - Data scheme of the data to store
- **options**: [BoxOption](#boxoption) (`optional`)
  - Object store options

Return value

- **[Box](#box)**

#### BoxDB.open()

> The `open()` method of the BoxDB interface open idb and create/update/delete object store based on registered models

```javascript
db.open();
```

Return value

- **Promise<[Event](https://developer.mozilla.org/en-us/docs/Web/API/Event)>**

#### BoxDB.transaction()

> The `BoxDB.transaction()` method takes an list of [TransactionTasks](#transactiontask) as an input, and perform tasks in transaction sequentially.
> Most important, if an error occurs in transaction, it is rolled back to the previous state.

Parameters

- **tasks**: [TransactionTask](#transactiontask)[]
  - Transaction tasks

Return value

- **void**

### TransactionTask

> The `TransactionTask` is a value object for using in [transaction()](#transaction). It can be created with `$` prefixed methods like [$get()](#$get), [$delete()](#$delete).

### BoxOptions

> Object store options

```typescript
interface BoxOptions {
  autoIncrement?: boolean;
  force?: boolean;
}
```

- **autoIncrement**: `boolean` (default: `false`)
  - Use [in-line key](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Basic_Concepts_Behind_IndexedDB#gloss_inline_key) for this object store
  - For [autoIncrement](https://developer.mozilla.org/en-US/docs/Web/API/IDBObjectStore/autoIncrement) flag
- **force**: `boolean` (default: `false`)
  - Force update when version update
  - WARNING: This option will be drop and recreating object store

### BoxScheme

> The `BoxScheme` is definition object for field name and data type and key/index options mapping

```typescript
interface BoxScheme {
  [field: string]: ConfiguredType | BoxDataTypes;
}

// BoxDB.Types
export enum BoxDataTypes {
  BOOLEAN = '1',
  NUMBER = '2',
  STRING = '3',
  DATE = '4',
  ARRAY = '5',
  OBJECT = '6',
  REGEXP = '7',
  FILE = '8',
  BLOB = '9',
  ANY = '0',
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

### BoxData

> Type of object based on model's [BoxScheme](#boxscheme)

```typescript
// Sample model
const User = db.box('user', {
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

### Box

> The Box object can be control specified object store or use as value

```javascript
const User = db.box('user', {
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

// As value
// (1) Create empty BoxData
const u1 = new User();
u1.name // string

// (2) Create with initial data
const u2 = new User({
  _id: 0,
  name: 'Jack',
  age: 12
});

// Model methods for single transactions
User.get(key);
User.put(value, key);
User.delete(key);
User.clear();
User.drop();
User.find(...filters).get(order, limit);
User.find(...filters).update(updateValue);
User.find(...filters).delete();
User.query(range).get(order, limit);
User.query(range).update(updateValue);
User.query(range).delete();

// Returns TransactionTask for BoxDB.transaction()
User.$get(key);
User.$put(key, value);
User.$delete(key);
User.$find(...filters).update(updateValue);
User.$find(...filters).delete();
User.$query(range).update(updateValue);
User.$query(range).delete();
```

Parameters

- **storeName**: `string`
  - Name of the object store
- **scheme**: [BoxScheme](#boxscheme)
  - Data scheme of the data to store
- **options**: [BoxOption](#boxoption) (`optional`)
  - Object store options

Methods

- Box.getName(): Returns object store name
- Box.getVersion(): Returns target database version
- Box.add(value, key): Add record to object store
- Box.get(key): Get record from object store
- Box.put(value[, key]): Put record to object store
- Box.delete(key): Delete record from object store
- Box.clear(key): Clear all records from object store
- Box.drop(key): Drop the object store
- Box.find(...filters): Returns `BoxCursorHandler`, Transaction by [cursor](https://developer.mozilla.org/en-US/docs/Web/API/IDBCursor)
  - find().get(): Get all of records
  - find().update(updateValue): Update records
  - find().delete(): Delete records
- Box.query(range): Returns `BoxCursorHandler`, Transaction by [cursor](https://developer.mozilla.org/en-US/docs/Web/API/IDBCursor)
  - query().get(): Get all of records
  - query().update(updateValue): Update records
  - query().delete(): Delete records
- [Box.$add()](#box$add)
- [Box.$put()](#box$put)
- [Box.$delete()](#box$delete)
- [Box.$find()](#box$find)

#### Box.getName()

> The `getName()` methods returns current object store name

```javascript
Model.getName();
```

Return value

- **string**

#### Box.getVersion()

> The `getVersion()` methods returns target version of database

```javascript
Model.getVersion();
```

Return value

- **number**

#### Box.add()

> The `add()` method of the BoxModel interface validate data and store to object store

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

- **Promise<[IDBValidKey](https://microsoft.github.io/PowerBI-JavaScript/modules/_node_modules_typedoc_node_modules_typescript_lib_lib_dom_d_.html#idbvalidkey)>**
  - Returns added record's key (both in/out-of-line key)

#### Box.get()

> The `get()` method of the BoxModel interface returns an specific record data from object store

```javascript
Model.get(key);
```

Parameters

- **key**: [IDBValidKey](https://microsoft.github.io/PowerBI-JavaScript/modules/_node_modules_typedoc_node_modules_typescript_lib_lib_dom_d_.html#idbvalidkey)
  - The key or key range that identifies the record to be retrieved.

Return value

- **Promise<[BoxData](#boxdata)>**

#### Box.put()

> The `put()` method of the BoxModel interface updates a given record in a database, or inserts a new record if the given item does not already exist.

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

#### Box.delete()

> The `delete()` method of the BoxModel interface deletes target record

```javascript
Model.delete(key);
```

Parameters

- **key**: [IDBValidKey](https://microsoft.github.io/PowerBI-JavaScript/modules/_node_modules_typedoc_node_modules_typescript_lib_lib_dom_d_.html#idbvalidkey)
  - The key that identifies the record to be deleted.

Return value

- **Promise<void>**

#### Box.find()

> The `find()` method of the BoxModel interface filtering records and get/updates/deletes record using [IDBCursor](https://developer.mozilla.org/en-US/docs/Web/API/IDBCursor)

```javascript
Model.find(filter);
```

### Box.query()

> WIP

Parameters

- **filter**: [CursorQuery](#cursorquery)

Return value

- **[BoxCursorHandler](#boxcursorhandler)**

#### Box.clear()

> The `BoxMode.clear()` method clears all of data in object store.

```javascript
Model.clear();
```

Return value

- **void**

#### Box.$add()

> The `$add()` of the BoxModel interface returns [TransactionTask](#transactiontask) for adding a record in [transaction()](#boxdbtransaction)

> And also method names that return [TransactionTask](#transactiontask) have `$` prefix on front

```javascript
Model.$add(value[, key]);
Model.$add({ id: 2, name: 'Carl', age: 12 });
```

Parameters

- **value**: [BoxData](#boxdata)
  - The value to be stored.
- **key**: [IDBValidKey](https://microsoft.github.io/PowerBI-JavaScript/modules/_node_modules_typedoc_node_modules_typescript_lib_lib_dom_d_.html#idbvalidkey) (`optional`)
  - The key to use to identify the record. If unspecified, it results to null.
  - Using this parameter when model defined with `autoIncrement` option.

Return value

- **[TransactionTask](#transactiontask)**

#### Box.$put()

> The `$put()` of the BoxModel interface returns a [TransactionTask](#transactiontask) for updating or adding a record in [transaction()](#boxdbtransaction)

```javascript
Model.$put(value[, key]);
```

Parameters

- **value**: [BoxData](#boxdata)
  - The item you wish to update (or insert).
- **key**: [IDBValidKey](https://microsoft.github.io/PowerBI-JavaScript/modules/_node_modules_typedoc_node_modules_typescript_lib_lib_dom_d_.html#idbvalidkey) (`optional`)
  - The key that identifies the record to be updated.
  - Using this parameter when model defined with `autoIncrement` option.

Return value

- **[TransactionTask](#transactiontask)**

#### Box.$delete()

> The `$delete()` of the BoxModel interface returns a [TransactionTask](#transactiontask) for deleting specified record in [transaction()](#boxdbtransaction)

```javascript
Model.$delete(key);
```

Parameters

- **value**: [BoxData](#boxdata)
  - The item you wish to update (or insert).
- **key**: [IDBValidKey](https://microsoft.github.io/PowerBI-JavaScript/modules/_node_modules_typedoc_node_modules_typescript_lib_lib_dom_d_.html#idbvalidkey) (`optional`)
  - The key that identifies the record to be updated.
  - Using this parameter when model defined with `autoIncrement` option.

Return value

- **key**: [IDBValidKey](https://microsoft.github.io/PowerBI-JavaScript/modules/_node_modules_typedoc_node_modules_typescript_lib_lib_dom_d_.html#idbvalidkey)
  - The key that identifies the record to be deleted.

#### Box.$find()

> The `$find()` method of the BoxModel interface returns a [TransactionTask](#transactiontask) for filtering records and update/delete via [IDBCursor](https://developer.mozilla.org/en-US/docs/Web/API/IDBCursor) in [transaction()](#boxdbtransaction)

```javascript
Model.$find(filter);
```

Parameters

- **filter**: [CursorQuery](#cursorquery)

Return value

- **[BoxCursorTask](#boxcursortask)**

### BoxCursorHandler

> The `BoxCursorHandler` interface using [IDBCursor](https://developer.mozilla.org/en-US/docs/Web/API/IDBCursor)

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

Model.query().get(order, limit);
Model.query().update(value);
Model.query().delete();
```

Methods

- [BoxCursorHandler.get()](#boxcursorhandlerget): Get records from object store
- [BoxCursorHandler.update()](#boxcursorhandlerupdate): Update records in object store
- [BoxCursorHandler.delete()](#boxcursorhandlerdelete): Delete records in object store

#### BoxCursorHandler.get()

> The `get()` method of the BoxCursorHandler interface uses [IDBCursor](https://developer.mozilla.org/en-US/docs/Web/API/IDBCursor) and returns a filtered list of record data from object store.

```javascript
Model.find(...).get(order, limit);
Model.query(...).get(order, limit);
```

Parameters

- **order**: [BoxDB.Order](#boxdborder) (`optional`)
  - Default: **BoxDB.Order.ASC**
  - Uses in open [IDBCursor](https://developer.mozilla.org/en-US/docs/Web/API/IDBCursor)
  - Ordering based on specified index (default: [in-line key](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Basic_Concepts_Behind_IndexedDB#gloss_inline_key))
    - Can be using specified index with [CursorQuery](#cursorquery) of find/find2
- **limit**: `number` (`optional`)
  - Default: _unlimited_
  - If you need only a specified number of records from a object store, use a limit parameter.

Return value

- **[BoxCursorHandler](#boxcursorhandler)**

#### BoxCursorHandler.update()

> WIP

#### BoxCursorHandler.delete()

> WIP

### BoxCursorTask

> Data transaction with [cursor](https://developer.mozilla.org/en-US/docs/Web/API/IDBCursor)

```typescript
// TODO
```

Methods

- [BoxCursorTask.update()](#boxcursortaskupdate)
- [BoxCursorTask.delete()](#boxcursortaskdelete)

#### BoxCursorTask.update()

> WIP

#### BoxCursorTask.delete()

> WIP
