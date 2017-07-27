## Welcome to the RiotGamesApi.AspNetCore wiki!

# Usage
- ADD **services.AddLeagueOfLegendsApi** TO [here](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.Web/Startup.cs#L43) 
```c#
services.AddLeagueOfLegendsApi("your_key",
            (cache) =>
            {
                cache.EnableStaticApiCaching = true;
                cache.StaticApiCacheExpiry = new TimeSpan(1, 0, 0);
                return cache;
            });
//OR
services.AddLeagueOfLegendsApi("your key",
            (cache) =>
            {
                
              //overrides default values
              cache.EnableStaticApiCaching = true;
              cache.StaticApiCacheExpiry = new TimeSpan(1, 0, 0);

              //custom caching is activated
              //working for any api except static-api
              cache.EnableCustomApiCaching = true;
              //summoner-profiles are cached for 5sec
              cache.AddCacheRule(LolUrlType.NonStatic, 
                          LolApiName.Summoner, new TimeSpan(0, 0, 5));
              //

                return cache;
            },
             (limits) =>
          {
              limits.ClearMatchApiXMethodRateLimit();//removes default value
              limits.ClearXAppRateLimits();//removes default  value
              limits.ClearXMethodRateLimits();//removes default value
              //overrides default values
              limits.DisableLimiting = false;
              limits.AddXAppRateLimits(new Dictionary<TimeSpan, int>()
              {
                  {new TimeSpan(0, 2, 0), 100 },
                  {new TimeSpan(0, 0, 1), 20 }
              });

              limits.AddXMethodRateLimits(new Dictionary<TimeSpan, int>()
              {
                  {new TimeSpan(0, 10, 0), 1200000 },
                  {new TimeSpan(0, 0, 10), 20000 }
              });

              limits.SetMatchApiXMethodRateLimit(new TimeSpan(0, 0, 10), 500);
              return limits;
          }););
```
- OR DEFAULT (Cache False)
```c#
        services.AddLeagueOfLegendsApi("your key");
```
- ADD **app.UseRiotGamesApi();** TO [here](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.Web/Startup.cs#L109)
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
 - [ApiCache code](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.Web/Startup.cs#L45)

#### RateLimiting  Configuration
 - [RateLimit code](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.Web/Startup.cs#L60)

#### More
- [Examples](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.Tests/RiotGamesApis/CHAMPION_MASTERY_V3.cs)
- [Sample Project](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.Web/Controllers/HomeController.cs)
- [Explanation](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.AspNetCore/readme.txt)