Dataset allows you to load delimited files and parse then to convert them into Array of NArrays.

## Usage

```js
import toynn from "toynn";

const myDataset = await toynn.Dataset.from("./iris.csv");
```

You can pass a path or a URL or an Array of NArray.

## Methods

### constructor(NArray[])

You can directly convert an Array of NArrays to Dataset.

### get(index: number): NArray

Returns NArray for the specified index.

### slice(...selection: Array[]): Dataset

Use this to slice a Dataset vertically(column-wise).

### get length(): number

Returns the number of elements present in Dataset.

### toArray()

Converts Dataset to Array of NArrays

### onGet(element: NArray): NArray

You can override this to perform operations on a single element.

It is called automatically by the get function.

## Static Methods

### async from(loc: string | Array<NArray>, options: DatasetOptions)

You can use this static function to create Dataset from, a path, an URL or Array of NArrays.

A file loaded from a URL is cached for 1 day.

## DatasetSlice

Lazily rearranges data inside Dataset.

Faster than normal shuffling.

### Methods

#### constructor(dataset: Dataset | DatasetSlice, arrangement: Array<number>)

Creates a DatasetSlice from the specified Dataset.

#### get(index: number): NArray

Works similarly to `Dataset.get()`

#### slice(...selection: number): Dataset

Works similarly to `Dataset.slice()`

#### get length(): number

Returns the number of elements present in DatasetSlice.

#### toArray()

Converts DatasetSlice to Array of NArrays

#### onGet(element: NArray): NArray

You can override this to perform operations on a single element.

## DatasetOptions

#### delimiter?: string

While parsing this will be used to split a single line. Defaults to ','

#### headerCol?: number

These many lines will be skipped when reading the data. Defaults to 1