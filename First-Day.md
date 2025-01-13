## Task 1
Implementing client side fetching and pagination.
Implement the following;
- Get the parameter from the query string to determine the page number
- Fetch the list of shoes from the API by using the useSWR hook
- Display the list of shoes using the ShoeCard component
- Implement pagination using the Pagination component

> Tip: useSWR is a React hook that allows you to fetch data from the server and keep it insync with the server data.
> You can use it like this;
> ```javascript
> const { data, error, isLoading } = useSWR('/api/shoes', fetcher)
> ```
> where fetcher is a function that fetches the data from the server.

> Tip: To get query parameters from the URL, try using useSearchParam hook from 'next/navigation'.

Resources
- [swr](https://swr.vercel.app)
- [useSearchParam](https://nextjs.org/docs/app/api-reference/functions/use-search-params)
