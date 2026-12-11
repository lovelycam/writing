# Asynchronous Network API Calls in Python

A *synchronous* call is like ordering a latte at the coffee bar, then waiting there for the cashier to make your latte. No other barista can help. You stand at the bar until the cashier makes the latte. The next customer can order when your latte has been given to you.

An *asynchronous* call is like ordering a latte at the coffee bar, then sitting down at a table and reading your book. The cashier hands your order off to a barista and helps the next customer. When the barista makes your latte, you go and retrieve it. Enjoy.

The same concepts apply to network API calls. Synchronous calls wait and block the process until the desired information is retrieved. Asynchronous calls let the program do other work while it waits. In Python, `asyncio` typically does this on a single thread: an *event loop* pauses a task that is waiting for a response and runs another task in the meantime.

Both calls *wait*, but the difference is whether or not the calls block. Synchronous calls block. Asynchronous calls do not.

This document describes a simple asynchronous approach for retrieving and displaying weather information. You will use the [OpenWeatherMap API](https://openweathermap.org) to retrieve the current temperature for several US zip codes at the same time.

For further discussion on asynchronous and synchronous programming, refer to the [Python documentation on coroutines and tasks](https://docs.python.org/3/library/asyncio-task.html).

## Prerequisites
- A [supported version of Python](https://devguide.python.org/versions/)
- The `aiohttp` library: `python -m pip install aiohttp`
- An [OpenWeatherMap API key](https://home.openweathermap.org/api_keys). A new key can take a few hours to become active.

Store your API key in an environment variable so that it stays out of your code. On macOS or Linux:

```bash
export OPENWEATHER_API_KEY="your-key"
```

On Windows (PowerShell):

```powershell
$env:OPENWEATHER_API_KEY="your-key"
```

## Example Code
Save the following code in a file named `weather.py`:

```python
import asyncio
import os

import aiohttp

URL = 'https://api.openweathermap.org/data/2.5/weather'
ZIP_CODES = ['94145', '10001', '60601']


async def get_temperature(session, zip_code, api_key):
    params = {'zip': zip_code, 'units': 'imperial', 'appid': api_key}
    async with session.get(URL, params=params) as response:
        response.raise_for_status()
        data = await response.json()
        return data['main']['temp']


async def main():
    api_key = os.environ['OPENWEATHER_API_KEY']
    async with aiohttp.ClientSession() as session:
        temperatures = await asyncio.gather(
            *(get_temperature(session, zip_code, api_key) for zip_code in ZIP_CODES)
        )
    for zip_code, temperature in zip(ZIP_CODES, temperatures):
        print(f'{zip_code}: {temperature} degrees Fahrenheit')


try:
    asyncio.run(main())
except aiohttp.ClientResponseError as error:
    # Print only the status and reason. The full error includes your API key.
    print(f'Request failed: {error.status} {error.message}')
```

Run the program:

```bash
python weather.py
```

## Example Output
```
94145: 64.13 degrees Fahrenheit
10001: 41.5 degrees Fahrenheit
60601: 33.8 degrees Fahrenheit
```

## Implementation Details
`asyncio.run(main())` starts the event loop, runs `main()` until it finishes, and then closes the loop.

The `async def` keywords define a *coroutine*. Inside a coroutine, `await` pauses execution until a result is ready, which lets the event loop run other tasks.

`main()` creates one [client session](https://docs.aiohttp.org/en/stable/client_reference.html) and shares it among all the requests:

```python
async with aiohttp.ClientSession() as session:
```

[`asyncio.gather()`](https://docs.python.org/3/library/asyncio-task.html#asyncio.gather) runs the requests concurrently and returns the temperatures in the same order as the zip codes. The program does not wait for one response before sending the next request.

```python
temperatures = await asyncio.gather(
    *(get_temperature(session, zip_code, api_key) for zip_code in ZIP_CODES)
)
```

Each call to `get_temperature()` sends one request. For information about the parameters, see the [current weather API documentation](https://openweathermap.org/current).

```python
async with session.get(URL, params=params) as response:
```

`raise_for_status()` raises an exception for an error response, such as `401` for an invalid API key. Otherwise, `response.json()` converts the response body to a dictionary, and the function returns the temperature.

```python
response.raise_for_status()
data = await response.json()
return data['main']['temp']
```
