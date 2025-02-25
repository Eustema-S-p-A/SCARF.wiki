
This SCARF wiki page provides a template for writing a module for adding a new RAG framework to SCARF. The module should contains methods for interacting with an API, uploading documents, sending queries, and retrieving responses.
 
### Usage
 
#### 1. Define Your API Client
Modify or implement a class that interacts with your chosen RAG-based API. Below is a general structure:
 
```python
import requests
import logging
 
class RAGAPIClient:
    def __init__(self, base_url: str, api_key: str):
        logging.info("Initializing API Client")
        self.base_url = base_url
        self.api_key = api_key
        self.headers = {'Authorization': f'Bearer {self.api_key}', 'accept': 'application/json'}
        self.verify_auth()
 
    def verify_auth(self):
        """Verify authentication with the API."""
        url = f"{self.base_url}/auth"
        response = requests.get(url, headers=self.headers)
        return response.json()
 
    def upload_document(self, file_path: str):
        """Upload a document for processing."""
        url = f"{self.base_url}/upload"
        with open(file_path, 'rb') as file:
            files = {'file': file}
            response = requests.post(url, headers=self.headers, files=files)
        return response.json()
 
    def send_message(self, message: str):
        """Send a query to the model."""
        url = f"{self.base_url}/query"
        payload = {"message": message}
        response = requests.post(url, headers=self.headers, json=payload)
        return response.json()
```
 
#### 2. Initialize the Client in SCARF by adding the new module to the main script code.
```python
# Replace with your API details
BASE_URL = "https://your-api-instance.com"
API_KEY = "your-api-key"
 
client = RAGAPIClient(BASE_URL, API_KEY)
```
 