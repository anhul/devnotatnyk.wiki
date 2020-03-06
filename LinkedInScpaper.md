```python
from time import sleep
from selenium import webdriver
from selenium.common.exceptions import NoSuchElementException
from pprint import pprint
chrome_driver_path = "C:\\Users\\huliiand\\webdriver\\chromedriver.exe"

lin_login_page = "https://www.linkedin.com/login"
lin_creds = {"user": "d13deev@gmail.com",
             "password": "d13tHirddeev"}

tieto_page = "https://www.linkedin.com/company/tieto/"

POST_DIV_XPATH = "//div[@class='occludable-update ember-view']"
WAIT_COMMENT_TIMEOUT = 0.1


def get_ids_of_post_div_tags(driver):
    post_ids = []
    try:
        div_tags = driver.find_elements_by_xpath(POST_DIV_XPATH)
        for tag in div_tags:
            post_ids.append(tag.get_attribute("id"))
    except NoSuchElementException:
        print("No posts on page")

    return post_ids

def load_all_comments_in_comments_list():
    pass
def get_comments_from_comments_list(comments_list):
    pass

def get_comments_from_article(article):
    pass

if __name__ == "__main__":

    browser = webdriver.Chrome(chrome_driver_path)
    browser.get(lin_login_page)
    user_element = browser.find_element_by_id("username")
    user_element.send_keys(lin_creds["user"])
    pass_element = browser.find_element_by_id("password")
    pass_element.send_keys(lin_creds["password"])
    pass_element.submit()
    browser.get(tieto_page)
    tieto_page_html = browser.page_source
    # with open("page_source_code.html", "w", encoding="utf-8") as fp:
    #     fp.write(tieto_page_html)
    # #browser.close()

    # post_div = browser.find_element_by_xpath("//div[@class='occludable-update ember-view']")
    # post_div.get_attribute("id")
    post_list = get_ids_of_post_div_tags(browser)
    print(post_list)
    for post in post_list:
        comment_found = False
        try:
            comment_button = browser.find_element_by_xpath("//div[@id='{}']//button[@data-control-name='comments_count']".format(post))
            comment_found = True
        except NoSuchElementException:
            print("Comment button not found in post")

        if comment_found:
            comment_button.click()
            sleep(WAIT_COMMENT_TIMEOUT)
            try:
                comments_list = browser.find_element_by_xpath("//div[@id='{}']//div[@class='comments-comments-list ember-view']".format(post))
            except NoSuchElementException:
                pass



        #pprint(post.get_attribute('outerHTML'))












# chrome_options = webdriver.ChromeOptions()
# prefs = {"profile.managed_default_content_settings.images": 2}
# chrome_options.add_experimental_option("prefs", prefs)
# driver = webdriver.Chrome(chrome_options=chrome_options)
```