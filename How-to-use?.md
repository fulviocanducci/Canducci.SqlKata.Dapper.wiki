## How to use?

There are two `namespace` that can be used one has all the `methods` of the [Micro Orm Dapper](https://www.nuget.org/packages/Dapper/) and the other is a simpler `methods`.

**Using the `namespace` of the [Micro Orm Dapper](https://www.nuget.org/packages/Dapper/) `Builder()`:**

    using Canducci.SqlKata.Dapper.Extensions.Builder;
    using Canducci.SqlKata.Dapper.SqlServer; // For SqlServer

***

	- int Execute
	- Task<int> ExecuteAsync
	- IEnumerable<TReturn> Query<TFirst, TSecond, TThird, TFourth, TFifth, 
                                   TSixth, TReturn>
	- IEnumerable<TReturn> Query<TFirst, TSecond, TThird, TFourth, 
                                   TFifth, TReturn>
	- IEnumerable<TReturn> Query<TFirst, TSecond, TThird, TFourth, TReturn>
	- IEnumerable<TReturn> Query<TFirst, TSecond, TThird, TReturn>
	- IEnumerable<dynamic> Query
	- IEnumerable<TReturn> Query<TFirst, TSecond, TReturn>
	- IEnumerable<TReturn> Query<TReturn>
	- IEnumerable<T> Query<T>
	- IEnumerable<TReturn> Query<TFirst, TSecond, TThird, TFourth, TFifth, TSixth, 
                                   TSeventh, TReturn>
	- IEnumerable<object> Query
	- Task<IEnumerable<dynamic>> QueryAsync
	- Task<IEnumerable<TReturn>> QueryAsync<TFirst, TSecond, TReturn>
	- Task<IEnumerable<TReturn>> QueryAsync<TFirst, TSecond, TThird, TReturn>
	- Task<IEnumerable<TReturn>> QueryAsync<TFirst, TSecond, TThird, 
                                              TFourth, TReturn>
	- Task<IEnumerable<TReturn>> QueryAsync<TFirst, TSecond, TThird, TFourth, 
                                              TFifth, TReturn>
	- Task<IEnumerable<TReturn>> QueryAsync<TFirst, TSecond, TThird, TFourth, 
                                              TFifth, TSixth, TSeventh, TReturn>
	- Task<IEnumerable<TReturn>> QueryAsync<TReturn>
	- Task<IEnumerable<object>> QueryAsync
	- Task<IEnumerable<TReturn>> QueryAsync<TFirst, TSecond, TThird, 
                                              TFourth, TFifth, TSixth, TReturn>
	- Task<IEnumerable<T>> QueryAsync<T>
	- dynamic QueryFirst
	- object QueryFirst
	- T QueryFirst<T>
	- Task<object> QueryFirstAsync
	- Task<T> QueryFirstAsync<T>
	- T QueryFirstOrDefault<T>
	- object QueryFirstOrDefault
	- dynamic QueryFirstOrDefault
	- Task<object> QueryFirstOrDefaultAsync
	- Task<T> QueryFirstOrDefaultAsync<T>
	- GridReader QueryMultiple
	- Task<GridReader> QueryMultipleAsync
	- dynamic QuerySingle
	- object QuerySingle
	- T QuerySingle<T>
	- Task<T> QuerySingleAsync<T>
	- Task<object> QuerySingleAsync
	- T QuerySingleOrDefault<T>
	- Task<dynamic> QuerySingleOrDefaultAsync
	- Task<T> QuerySingleOrDefaultAsync<T>


**Using the `namespace` of the `SoftBuilder()`**

     using Canducci.SqlKata.Dapper.Extensions.SoftBuilder;
     using Canducci.SqlKata.Dapper.SqlServer; // For SqlServer

***

	- T FindOne<T>
	- async Task<T> FindOneAsync<T>
	- int UniqueResultToInt
	- async Task<int> UniqueResultToIntAsync
	- long UniqueResultToLong
	- async Task<long> UniqueResultToLongAsync
	- T UniqueResult<T>
	- async Task<T> UniqueResultAsync<T>
	- IEnumerable<T> List<T>
	- async Task<IEnumerable<T>> ListAsync<T>
	- bool SaveUpdate
	- async Task<bool> SaveUpdateAsync
	- bool SaveInsert
	- async Task<bool> SaveInsertAsync
