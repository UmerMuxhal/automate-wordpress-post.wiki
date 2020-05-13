# Module wordpress

## Class WordPress
This class opens a chrome window and use it for automating post on a WordPress site.
Automate WordPress Block Editor. Blocks that can be used are: Heading, Paragraph, Image, List and Custom HTML.
Each block can be customized.
Add post using docx file or html file.

## Constructor
Creates a new instance of chrome for a WordPress site

`class WordPress(site_url, login_url, chrome_driver_path, sleep_time=2, user_agent=False)`
### Parameter's Type
* :type site_url: str
* :type login_url: str
* :type chrome_driver_path: str
* :type sleep_time: int
* :type user_agent: bool
### Parameter's Description
* :param site_url: Home address of WordPress site.
* :param login_url: Login address of WordPress site.
* :param chrome_driver_path: Path of chrome webdriver for selenium
* :param sleep_time: Wait time (seconds) between execution of different tasks (default is 2)
* :param user_agent: Use random User-Agent for chrome (default is False)
### Example
wp = WordPress('mysite.com', 'mysite.com/wp-admin', 'path-to-chromedriver', 3, True)
