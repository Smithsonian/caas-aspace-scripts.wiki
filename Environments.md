# Environments

This Wiki page is used to describe our best practices for setting up environments for our scripts to run against.

## General Principles

- We follow the Twelve Factor App guidelines, specifically the [Config section](https://12factor.net/config) for environment management

## Best Practices

- Use virtual environments where possible. See [Python Virtual Environments: A Primer](https://realpython.com/python-virtual-environments-a-primer/) for a good introduction on how to set up a virtual environment using your IDE of choice.
- Use python-dotenv to create 3 .env files: .env.dev, .env.test, and .env.prod. In each, the following should be included:
  - as_un=archivesspace_username
  - as_pw=archivesspace_password
  - as_uri=url_to_archivesspace_production_api_8089 OR ASPACE_API=url_to_archivesspace_test_api_8089 OR ASPACE_API=url_to_archivesspace_dev_api_4567
  - db_un=archivesspace_database_username
  - db_pw=archivesspace_database_password
  - db_host=archivesspace_database_hostname
  - db_name=archivesspace_database_name
  - db_port=archivesspace_port_number

- Previously, we used a secrets.py file to keep track login credentials and test/production URLs for connecting to the ArchivesSpace API. The following are typically included in secrets.py:
  - as_un = "archivesspace_username"
  - as_pw = "archivesspace_pw"
  - as_api_prod = "url_to_archivesspace_production_api_8089"
  - as_api_stag = "url_to_archivesspace_test_api_8089"
 
- Additional credentials you can include in the .env files to connect to the ArchivesSpace database include:
  - as_dbstag_un = "archivesspace_test_database_username"
  - as_dbstag_pw = "archivesspace_test_database_pw"
  - as_dbstag_host = "archivesspace_test_database_hostname"
  - as_dbstag_database = "archivesspace_test_database_name"
  - as_dbstag_port = "archivesspace_test_database_port_number"

## Environments

- [venv](https://docs.python.org/3/library/venv.html)
- [python-dotenv](https://pypi.org/project/python-dotenv/) (preferred)

## Code Example

To import and set a default environment variable, use the following:

```python
from dotenv import find_dotenv, load_dotenv

# Find  and load environment-specific .env file
env_file = find_dotenv(f'.env.{os.getenv("ENV", "dev")}')
load_dotenv(env_file)

archivesspace_instance = ArchivesSpace(os.getenv('ASPACE_API'), os.getenv('ASPACE_UN'), os.getenv('ASPACE_PW'))
```