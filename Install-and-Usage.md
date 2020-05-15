## Install
Use the package manager [pip](https://pip.pypa.io/en/stable/) to install Automate-WordPress-Post.

```bash
pip install automateWordPressPost
```


## Usage
```python
from automateWordPressPost.wordpress import WordPress
wp = WordPress('mysite.com', 'mysite.com/wp-admin', 'path-to-chromedriver')
wp.wp_login('email', 'password')
```


## Sample
```python
from automateWordPressPost.wordpress import WordPress

# Create instance for WordPress site
wp = WordPress("mysite.com", "mysite.com/wp-admin", "path-to-chromedriver")

# Login
wp.wp_login("email", "password")

# Maximize Window
wp.maximize_window()

# Add new post
wp.post_new("Post Title", "Technology", "tech", "featured", "This is excerpt for this post")

# Add a heading block
wp.post_content_block_heading("Heading 1", "h1", "#1bbafe")

# Add a paragraph block
paragraph = "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et " \
            "dolore magna aliqua. Diam maecenas sed enim ut. Suspendisse interdum consectetur libero id faucibus " \
            "nisl tincidunt eget. Sagittis orci a scelerisque purus semper eget duis at tellus. Vitae ultricies leo " \
            "integer malesuada nunc. Pharetra magna ac placerat vestibulum lectus mauris ultrices eros. Auctor augue " \
            "mauris augue neque gravida in fermentum et. Orci ac auctor augue mauris augue neque gravida in " \
            "fermentum. Maecenas accumsan lacus vel facilisis volutpat. Enim neque volutpat ac tincidunt vitae " \
            "semper quis lectus nulla. Sed turpis tincidunt id aliquet risus feugiat. Quis risus sed vulputate odio " \
            "ut enim blandit volutpat."
wp.post_content_block_paragraph(paragraph, 'right', None, 10, False, '#1bbafe', '#00a337')

# Add an image block
wp.post_content_block_image("tech", "tech", None, 'center', True, alt, "full", 400, 400, 100)

# Add a list block
wp.post_content_block_list(paragraph)

# Add a html block
html = '<a href="https://example.com/home">Home</a>'
wp.post_content_block_html(html)

# Publish post
wp.post_publish()

# Print errors
print(wp.get_errors)

# Close browser
wp.close()
```