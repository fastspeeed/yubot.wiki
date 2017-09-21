## xquant export tick to csv

- install Xquant
- new strategy file in Xquant and  named with SaveTicks
- copy [SaveTicks](https://github.com/fastspeeed/yubot/blob/master/mongodb/SaveTicks..java) content to the file.
- modified `savePath` to you want save path
```
	/**
	 * file path
	 */
	 String SavePath="f:/history/data/tick/";
```
- execute 'test command' on the strategy.
- choose the contract and range and execute
- check if file create in the given path.

## create collection in mongodb
create unique index {symbol:1,date:1} for avoid repeat date

## install  [cvs-to-mongoDB](https://github.com/YuSpeed/cvs-to-mongoDB)

