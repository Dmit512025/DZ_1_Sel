from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from webdriver_manager.chrome import ChromeDriverManager

def test_successful_login(driver):
    driver.get("https://the-internet.herokuapp.com/login")

    driver.find_element(By.ID, "username").send_keys("tomsmith")
    driver.find_element(By.ID, "password").send_keys("SuperSecretPassword!")
    driver.find_element(By.CSS_SELECTOR, "button[type='submit']").click()

    # Ожидаем появления сообщения об успехе
    success_message = WebDriverWait(driver, 10).until(
        EC.visibility_of_element_located((By.ID, "flash"))
    )

    assert "You logged into a secure area!" in success_message.text
    assert driver.current_url == "https://the-internet.herokuapp.com/secure"
    assert driver.find_element(By.LINK_TEXT, "Logout").is_displayed(), "Кнопка Logout должна быть видна"


def test_unsuccessful_login(driver):
    driver.get("https://the-internet.herokuapp.com/login")

    driver.find_element(By.ID, "username").send_keys("tomsmith")
    driver.find_element(By.ID, "password").send_keys("WrongPassword123!")
    driver.find_element(By.CSS_SELECTOR, "button[type='submit']").click()

    error_message = WebDriverWait(driver, 10).until(
        EC.visibility_of_element_located((By.ID, "flash"))
    )

    assert "Your password is invalid!" in error_message.text
    assert "error" in error_message.get_attribute("class")
    assert driver.current_url == "https://the-internet.herokuapp.com/login"