# Asynchronous Network API Calls in Python

In this tutorial, you'll use the [OpenWeatherMap API](https://openweathermap.org) to get the current temperature for several US ZIP Codes concurrently, and see how that compares with requesting them one at a time.

A *synchronous* call is like ordering a latte, then waiting at the counter while the barista makes it. The barista can't take the next order until your latte is ready.

An *asynchronous* call is like ordering a latte, then sitting down with a book. The barista takes the next order while your latte is being made, and you pick it up when it's ready.

The same concepts apply to network API calls. Synchronous calls wait and block the program until the information arrives. Asynchronous calls let the program do other work while it waits. In Python, `asyncio` typically does this on a single thread: an *event loop* pauses a task that is waiting for a response and runs another task in the meantime. For background, see [Coroutines and tasks](https://docs.python.org/3/library/asyncio-task.html).

## Prerequisites
- A [supported version of Python](https://devguide.python.org/versions/)
- An [OpenWeatherMap API key](https://home.openweathermap.org/api_keys). A new key can take a few hours to become active.

## Set Up
1. Install the `aiohttp` library:

   ```bash
   python -m pip install aiohttp
   ```

   On macOS or Linux, you might need to type `python3` instead of `python`, here and when you run the program.

2. Store your API key in an environment variable so that it stays out of your code. On macOS or Linux:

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
   import time

   import aiohttp

   URL = 'https://api.openweathermap.org/data/2.5/weather'
   ZIP_CODES = ['94145', '10001', '60601']
   ```

2. In the same file, define a function that requests the temperature for one ZIP Code:

   ```python
   async def get_temperature(session, zip_code, api_key):
       params = {'zip': zip_code, 'units': 'imperial', 'appid': api_key}
       async with session.get(URL, params=params) as response:
           response.raise_for_status()
           data = await response.json()
           return data['main']['temp']
   ```

   The `async def` keywords define a *coroutine*. Inside a coroutine, `await` pauses execution until a result is ready, which lets the event loop run other tasks. `raise_for_status()` raises an exception for an error response, and `response.json()` converts the response body to a dictionary. For information about the parameters, see the [current weather API documentation](https://openweathermap.org/current).

3. Define a function that requests all the temperatures, times the requests, and prints the results:

   ```python
   async def main():
       api_key = os.environ['OPENWEATHER_API_KEY']
       start = time.perf_counter()
       async with aiohttp.ClientSession() as session:
           temperatures = await asyncio.gather(
               *(get_temperature(session, zip_code, api_key) for zip_code in ZIP_CODES)
           )
       elapsed = time.perf_counter() - start
       for zip_code, temperature in zip(ZIP_CODES, temperatures):
           print(f'{zip_code}: {temperature} degrees Fahrenheit')
       print(f'Elapsed time: {elapsed:.2f} seconds')
   ```

   All the requests share one [client session](https://docs.aiohttp.org/en/stable/client_reference.html). [`asyncio.gather()`](https://docs.python.org/3/library/asyncio-task.html#asyncio.gather) runs them concurrently, so the program doesn't wait for one response before sending the next request. It returns the temperatures in the same order as the ZIP Codes. The `*` passes each coroutine to `gather()` as a separate argument.

4. Start the event loop and report an error response from the API:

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
import time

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
    start = time.perf_counter()
    async with aiohttp.ClientSession() as session:
        temperatures = await asyncio.gather(
            *(get_temperature(session, zip_code, api_key) for zip_code in ZIP_CODES)
        )
    elapsed = time.perf_counter() - start
    for zip_code, temperature in zip(ZIP_CODES, temperatures):
        print(f'{zip_code}: {temperature} degrees Fahrenheit')
    print(f'Elapsed time: {elapsed:.2f} seconds')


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

The output looks like this. Your temperatures and time will differ.

```text
94145: 64.13 degrees Fahrenheit
10001: 41.5 degrees Fahrenheit
60601: 33.8 degrees Fahrenheit
Elapsed time: 0.17 seconds
```

## Compare With One Request at a Time
To see what concurrency saves, replace the `temperatures = await asyncio.gather(...)` statement in `main()` with this:

```python
        temperatures = [
            await get_temperature(session, zip_code, api_key)
            for zip_code in ZIP_CODES
        ]
```

Run the program again. Each request now waits for the one before it, so the elapsed time is roughly the sum of all the request times. With concurrent requests, it's closer to the time of the slowest one. The difference grows as you add ZIP Codes, although network speed varies from run to run.

Restore the `gather()` version before you continue.

## Next Steps
As written, one failed request stops the program from printing any temperatures. To report each failure and keep the other results, replace the `main()` function with this version:

```python
async def main():
    api_key = os.environ['OPENWEATHER_API_KEY']
    start = time.perf_counter()
    async with aiohttp.ClientSession() as session:
        results = await asyncio.gather(
            *(get_temperature(session, zip_code, api_key) for zip_code in ZIP_CODES),
            return_exceptions=True,
        )
    elapsed = time.perf_counter() - start
    for zip_code, result in zip(ZIP_CODES, results):
        if isinstance(result, aiohttp.ClientResponseError):
            print(f'{zip_code}: {result.status} {result.message}')
        elif isinstance(result, BaseException):
            raise result
        else:
            print(f'{zip_code}: {result} degrees Fahrenheit')
    print(f'Elapsed time: {elapsed:.2f} seconds')
```

With [`return_exceptions=True`](https://docs.python.org/3/library/asyncio-task.html#asyncio.gather), `gather()` returns each exception in the list of results instead of raising the first one.

As you add more ZIP Codes, also consider limiting how many requests run at once with [`asyncio.Semaphore`](https://docs.python.org/3/library/asyncio-sync.html#asyncio.Semaphore), so that you stay within the API's rate limit.

## Troubleshooting
| Message | Cause | Solution |
| --- | --- | --- |
| `ModuleNotFoundError: No module named 'aiohttp'` | The library isn't installed for the Python you're running. | Run `python -m pip install aiohttp`, using the same `python` command that you use to run the program. |
| `error: externally-managed-environment` | Your Python installation doesn't allow installing libraries directly. | Create and activate a [virtual environment](https://docs.python.org/3/library/venv.html#how-venvs-work), and then install `aiohttp` again. |
| `SSLCertVerificationError: [SSL: CERTIFICATE_VERIFY_FAILED]` | Python can't verify the server's certificate. | See [Certificate Errors](#certificate-errors). |
| `KeyError: 'OPENWEATHER_API_KEY'` | The environment variable isn't set in this terminal. | Set the variable as shown in [Set Up](#set-up). |
| `Request failed: 401 Unauthorized` | The API key is wrong or not yet active. | Check the key. If it's new, wait a few hours and try again. |
| `Request failed: 404 Not Found` | The API doesn't recognize a ZIP Code. | Check the values in `ZIP_CODES`. |

### Certificate Errors
Trusted certificates may be missing or out of date, or a company proxy may be inspecting traffic.

- **macOS (python.org installer):** Run `open "/Applications/Python 3.x/Install Certificates.command"`, replacing `3.x` with your version.
- **Windows:** Install system updates.
- **Linux:** Install or update the `ca-certificates` package.
- **Company network:** Ask IT for the root certificate, and set `SSL_CERT_FILE` to its path.
