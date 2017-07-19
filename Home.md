## Welcome to the RiotGamesApi.AspNetCore wiki!

# Usage
- ADD **services.AddLeagueOfLegendsApi** TO [here](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.Web/Startup.cs#L41) 
```c#
            services.AddLeagueOfLegendsApi("your key", (cache) =>
            {
                cache.EnableStaticApiCaching = true;
                cache.StaticApiCacheExpiry = new TimeSpan(1, 0, 0);
                return cache;
            });
```
- OR DEFAULT (CACHE FALSE)
```c#
        services.AddLeagueOfLegendsApi("your key");
```
- ADD **app.UseRiotGamesApi();** TO [here](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.Web/Startup.cs#L75)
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
- option 2 [more](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.Tests/CHAMPION_V3.cs)
```c#
var rit = await new ApiCall()
                .SelectApi<ChampionListDto>(LolApiName.Platform)
                .For(LolApiMethodName.Champions)
                .AddParameter()
                .Build(ServicePlatform.TR1)
                .GetAsync();
```

- [More Examples](https://github.com/msx752/RiotGamesApi.AspNetCore/tree/master/RiotCaller.Tests)
- [Sample Project](https://github.com/msx752/RiotGamesApi.AspNetCore/blob/master/RiotCaller.Web/Controllers/HomeController.cs)