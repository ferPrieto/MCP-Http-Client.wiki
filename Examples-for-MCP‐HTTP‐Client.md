## 1. Simple GET Requests (No Auth) - "It Just Works"

**SpaceX - Latest Launch**
`"Get the latest SpaceX launch from https://api.spacexdata.com/v5/launches/latest"`

**Rick and Morty - Character Info** 
`"Get character data from https://rickandmortyapi.com/api/character/1"`

## 2. POST Requests (No Auth) - "Easy Data Creation"

**JSONPlaceholder - Create a Post** 
`"POST to https://jsonplaceholder.typicode.com/posts with body {title: 'My First API Test', body: 'This is so easy!', userId: 1}"`

**Reqres - Create User** 
`"Send POST request to https://reqres.in/api/users with JSON body {name: 'Sarah Connor', job: 'Product Manager'}"`

**SpaceX Query API - Filter Launches** 
`"POST to https://api.spacexdata.com/v4/launches/query with body {query: {upcoming: true}, options: {limit: 5}}"`

## 3. POST with Headers (Bearer Token) - "Authentication Made Simple"

**GitHub GraphQL API** 
`"POST to https://api.github.com/graphql with header Authorization: Bearer YOUR_GITHUB_TOKEN and body {query: '{ viewer { login name }}'}"`

**Reqres - Register User (Simulated Auth)**
`"POST to https://reqres.in/api/register with headers Content-Type: application/json and body {email: 'eve.holt@reqres.in', password: 'pistol'}"`

## 4. GraphQL Queries (No Auth) - "Complex Queries, Simple Language"

**Countries API - Get Country Info**
`"Query GraphQL at https://countries.trevorblades.com with query: { country(code: \"US\") { name capital currency emoji } }"`

**Rick and Morty GraphQL**
`"GraphQL query to https://rickandmortyapi.com/graphql with query: { characters(page: 1, filter: {name: \"rick\"}) { results { name status species } } }"`

**SpaceX GraphQL - Upcoming Launches**
`"Query GraphQL at https://spacex-production.up.railway.app with query: { launchNext { mission_name launch_date_local rocket { rocket_name } } }"`

## 5. GraphQL with Variables - "Power User Features"

**Countries API with Variables**
`"GraphQL query to https://countries.trevorblades.com with query: query GetCountry($code: ID!) { country(code: $code) { name capital } } and variable code=ES"`

**AniList Anime Search**
`"Query GraphQL at https://graphql.anilist.co with query: query ($search: String) { Media(search: $search, type: ANIME) { title { romaji english } episodes } } and variable search=Naruto"`

## 6. POST with Custom Headers - "Full Control When You Need It"

**HTTPBin Echo Test**
`"POST to https://httpbin.org/post with header X-Custom-Header: MyValue and header User-Agent: MCP-Client and body {test: 'data'}"`

**JSONPlaceholder with Auth Simulation**
`"Send POST to https://jsonplaceholder.typicode.com/posts with Authorization header Bearer fake-token-123 and body {title: 'Authenticated Post', body: 'Testing auth headers'}"`

## 7. GraphQL with Authentication - "Secure APIs Made Easy"

**GitHub GraphQL - Your Profile**
`"Query GraphQL at https://api.github.com/graphql with header Authorization: Bearer YOUR_TOKEN and query: { viewer { repositories(first: 5) { nodes { name description } } } }"`

