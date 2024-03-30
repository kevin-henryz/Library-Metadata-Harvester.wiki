## Technical Overview
### Compatibility

- **MacOS**
    - Versions: 
- **Windows**
    - Versions:
- **Linux**
    - Versions:

---

### Target Information
Currently none of the targets in this program are using an API key.
- **APIs**
    - Harvard, Library of Congress, Open Library, Google Books (partial returns) 
- **Webscraping**
    - Columbia, Cornell, Duke, Indiana, Johns Hopkins, North Carolina State, Pennsylvania State, Stanford, Yale

---

### Extension or Modification of Targets

#### Adding an API Target

All the API targets are located in the `src/apis` directory. Each target class will extend from class `BaseAPI` and must contain two methods, `fetch_metadata()` and `parse_response()`.

```python
class BaseAPI:
    def fetch_metadata(self, identifier, input_type):
        raise NotImplementedError

    def parse_response(self, response, identifier, input_type):
        raise NotImplementedError
```

Each new target must be defined by a new class and inherit `BaseAPI`. It must export a dictionary. Example:

```python
class NewTargetAPI(BaseAPI):

    def __init__(self):
        . . . 
        self.base_url = "https://www.newtargetapis.com/this/is/the/baseurl"
        self.catalog_data = {
            'ISBN': [],
            'OCN': '',
            'LCCN': [],
            'LCCN_Source': []
        . . . 
        }

    def fetch_metadata(self, identifier, input_type):
        . . .
        return self.parse_response(response, identifier, input_type)


    def parse_response(self, response, identifier, input_type):
        . . .
        self.catalog_data = vd.optimize_dictionary(self.catalog_data)  # validates dictionary
        return {k.lower(): v for k, v in self.catalog_data.items()}  # returns validated dictionary
```

#### Adding a Webscraping Target

All the Webscraping targets are located in the `src/webScraping` directory. Each target class will extend from class `BaseScraping` and must contain two methods, `fetch_metadata()` and `parse_response()`.

```python
class BaseScraping:
    def fetch_metadata(self, identifier, input_type):
        raise NotImplementedError
    
    def is_online(self, url='http://www.google.com/', timeout=5):
        """Check if the internet connection is available."""
        try:
            requests.get(url, timeout=timeout)
            return True
        except (requests.ConnectionError, requests.Timeout):
            return False
```

Each new target must be defined by a new class and inherit `BaseScraping`. It must export a dictionary. Example:

```python
class NewWebscrapingTargetAPI(BaseScraping):
    def __init__(self):
        . . .
        self.catalog_data = {
            'ISBN': [],
            'OCN': '',
            'LCCN': [],
            'LCCN_Source': []
        . . . 
        }

    def fetch_metadata(self, identifier, input_type):
        . . .
        return self.parse_response(response, identifier, input_type)


    def parse_response(self, response, identifier, input_type):
        . . .
        self.catalog_data = vd.optimize_dictionary(self.catalog_data)  # validates dictionary
        return {k.lower(): v for k, v in self.catalog_data.items()}  # returns validated dictionary
```
---

### Validation Method

The validation method can be found at `src/util/dictonaryValidationMethod.py`. It takes in a dictionary, cleans, validates, and chooses the optimal choice for each key's value.

---

### Database

Database is SQLite3

![screenshot of database schema](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/db-lmh.png?raw=true)

