# Asynchronous Network API Calls in Python

A *synchronous* call is like ordering a latte, then waiting at the counter while the barista makes it. The barista can't take the next order until your latte is ready.

An *asynchronous* call is like ordering a latte, then sitting down with a book. The barista takes the next order while your latte is being made, and you pick it up when it's ready.

The same concepts apply to network API calls. Synchronous calls wait and block the process until the desired information is retrieved. Asynchronous calls let the program do other work while it waits. In Python, `asyncio` typically does this on a single thread: an *event loop* pauses a task that is waiting for a response and runs another task in the meantime.

In this tutorial, you'll use the [OpenWeatherMap API](https://openweathermap.org) to get the current temperature for several US ZIP Codes concurrently. For background, see [Coroutines and tasks](https://docs.python.org/3/library/asyncio-task.html).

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

## Build the Program
1. Create a file named `weather.py`, then import the modules and define the endpoint and ZIP Codes:

   ```python
   import asyncio
   import os

   import aiohttp

   URL = 'https://api.openweathermap.org/data/2.5/weather'
   ZIP_CODES = ['94145', '10001', '60601']
   ```

2. Define a function that requests the temperature for one ZIP Code:

   ```python
   async def get_temperature(session, zip_code, api_key):
       params = {'zip': zip_code, 'units': 'imperial', 'appid': api_key}
       async with session.get(URL, params=params) as response:
           response.raise_for_status()
           data = await response.json()
           return data['main']['temp']
   ```

   The `async def` keywords define a *coroutine*. Inside a coroutine, `await` pauses execution until a result is ready, which lets the event loop run other tasks. `raise_for_status()` raises an exception for an error response, and `response.json()` converts the response body to a dictionary. For information about the parameters, see the [current weather API documentation](https://openweathermap.org/current).

3. Define a function that requests all the temperatures and prints them:

   ```python
   async def main():
       api_key = os.environ['OPENWEATHER_API_KEY']
       async with aiohttp.ClientSession() as session:
           temperatures = await asyncio.gather(
               *(get_temperature(session, zip_code, api_key) for zip_code in ZIP_CODES)
           )
       for zip_code, temperature in zip(ZIP_CODES, temperatures):
           print(f'{zip_code}: {temperature} degrees Fahrenheit')
   ```

   All the requests share one [client session](https://docs.aiohttp.org/en/stable/client_reference.html). [`asyncio.gather()`](https://docs.python.org/3/library/asyncio-task.html#asyncio.gather) runs them concurrently, so the program doesn't wait for one response before sending the next request. It returns the temperatures in the same order as the ZIP Codes. The `*` passes each coroutine to `gather()` as a separate argument.

4. Start the event loop and report any failed request:

   ```python
   try:
       asyncio.run(main())
   except aiohttp.ClientResponseError as error:
       # Print only the status and reason. The full error includes your API key.
       print(f'Request failed: {error.status} {error.message}')
   ```

## Complete Code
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

## Run the Program
```bash
python weather.py
```

## Example Output
```
94145: 64.13 degrees Fahrenheit
10001: 41.5 degrees Fahrenheit
60601: 33.8 degrees Fahrenheit
```

## Troubleshooting
| Message | Cause | Solution |
| --- | --- | --- |
| `ModuleNotFoundError: No module named 'aiohttp'` | The library isn't installed for the Python you're running. | Run `python -m pip install aiohttp`. |
| `SSLCertVerificationError: [SSL: CERTIFICATE_VERIFY_FAILED]` | Python can't verify the server's certificate. Trusted certificates may be missing or out of date, or a company proxy may be inspecting traffic. | **macOS (python.org installer):** run `open "/Applications/Python 3.x/Install Certificates.command"`, replacing `3.x` with your version.<br>**Windows:** install system updates.<br>**Linux:** install or update the `ca-certificates` package.<br>**Company network:** ask IT for the root certificate and set `SSL_CERT_FILE` to its path. |
| `KeyError: 'OPENWEATHER_API_KEY'` | The environment variable isn't set in this terminal. | Set the variable as shown in [Prerequisites](#prerequisites). |
| `Request failed: 401 Unauthorized` | The API key is wrong or not yet active. | Check the key. If it's new, wait a few hours and try again. |
| `Request failed: 404 Not Found` | The API doesn't recognize a ZIP Code. | Check the values in `ZIP_CODES`. |
