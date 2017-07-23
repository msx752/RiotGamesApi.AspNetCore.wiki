## Welcome to the RiotGamesApi.AspNetCore wiki!

# Usage
- ADD **services.AddLeagueOfLegendsApi** TO [here](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.Web/Startup.cs#L42) 
```c#
            services.AddLeagueOfLegendsApi("your key", (cache) =>
            {
                cache.EnableStaticApiCaching = true;
                cache.StaticApiCacheExpiry = new TimeSpan(1, 0, 0);
                return cache;
            });
//OR
services.AddLeagueOfLegendsApi("your_key",
            (cache) =>
            {
                cache.EnableStaticApiCaching = true;
                cache.StaticApiCacheExpiry = new TimeSpan(1, 0, 0);
                return cache;
            },
            (rateLimit) =>
            {
                return rateLimit.AddSeconds(1, 20).AddMinutes(2, 100);
            });
//OR
services.AddLeagueOfLegendsApi("RGAPI-a5dcfb69-f59g-4ddb-b407-f56852f359a1",
            (cache) =>
            {
                cache.EnableStaticApiCaching = true;
                cache.StaticApiCacheExpiry = new TimeSpan(1, 0, 0);
                return cache;
            },
            (rateLimit) =>
            {
                return rateLimit.AddSeconds(1, 20).AddMinutes(2, 100);
            });
```
- OR DEFAULT (Cache False, RateLimiting False)
```c#
        services.AddLeagueOfLegendsApi("your key");
```
- ADD **app.UseRiotGamesApi();** TO [here](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.Web/Startup.cs#L82)
```c#
 app.UseRiotGamesApi();
```



- Using with service [Example Code](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.Web/Controllers/HomeController.cs#L18)
```c#
using RiotGamesApi.AspNetCore;

public class HomeController : Controller
{
        public Api LolApi { get; set; }

        public HomeController(Api _api)
        {
            LolApi = _api;
        }
}
```
- option 1 
```c#
 var rit = await LolApi.NonStaticApi.ChampionMasteryv3.
GetChampionMasteriesBySummonerAsync(ServicePlatform.TR1, 466244);
```
- option 2 
```c#
 var rit =LolApi.NonStaticApi.ChampionMasteryv3.
GetChampionMasteriesBySummoner(ServicePlatform.TR1, 466244);
```
- option 3 
```c#
 var rit = new ApiCall()
                .SelectApi<List<ChampionMasteryDto>>(LolApiName.ChampionMastery)
                .For(LolApiMethodName.ChampionMasteries)
                .AddParameter(new ApiParameter(LolApiPath.BySummoner, (long)466244))
                .Build(ServicePlatform.TR1)
                .Get();
```
- option 4
```c#
 var rit = await new ApiCall()
                .SelectApi<List<ChampionMasteryDto>>(LolApiName.ChampionMastery)
                .For(LolApiMethodName.ChampionMasteries)
                .AddParameter(new ApiParameter(LolApiPath.BySummoner, (long)466244))
                .Build(ServicePlatform.TR1)
                .GetAsync();
```

#### Caching Configuration
 - [ApiCache code](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.Web/Startup.cs#L43)

#### RateLimiting  Configuration
 - [RateLimit code](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.Web/Startup.cs#L49)

#### More
- [Examples](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.Tests/RiotGamesApis/CHAMPION_MASTERY_V3.cs)
- [Sample Project](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.Web/Controllers/HomeController.cs)
- [Explanation](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.AspNetCore/readme.txt)