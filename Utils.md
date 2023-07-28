These methods allow you to perform basic tasks.

## Methods

### shuffle: (arr: number | Array<any> | Dataset | DatasetSlice): Array<number> | DatasetSlice

Shuffles the provided arr.

### onehotEncode: (x: number, classes: number): Array<number>

Returns Array from the passed x after one-hot encoding it as per the classes specified.

### createBatch: (array: Array<any> | Dataset | DatasetSlice,batchSize: number): Array<Array<any>>

Returns batches of the array passed as per the specified batchSize.

### trainTestSplit: (X: Dataset,y: Dataset,{ testSize, shuffle = false }: TrainTestSplitInput): DatasetSlice[]

Returns Array of DatasetSlice[trainX,testX,trainY,testY] as per the specified configuration.

## References

- [Logic for shuffle is taken from here](https://stackoverflow.com/a/11935263)