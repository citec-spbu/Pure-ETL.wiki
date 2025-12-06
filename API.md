Точка входа: https://pure.spbu.ru/ws/api/522/api-docs/index.html

Документация: https://pure.spbu.ru/ws/api/522/api-docs/documentation/Content/Topics/Web_Services_Intro.htm

Пример выгрузка оргструктуры:

```python
response = requests.get("https://pure.spbu.ru/ws/api/522/organisational-units/%s" % uuid,
                            headers={"api-key": "xxxxxx", "Accept": "application/json"})
```

Cписок проектов:
```python
    navigation_link = "https://pure.spbu.ru/ws/api/522/awards?size=250"
    cursor = db.DATABASE.cursor()
    counter = 0
    org_data_cache = {}
    while navigation_link:
        response = requests.get(navigation_link, headers={"api-key": "xxxxx",
                                                          "Accept": "application/json"})
        content = response.content
        offset_error = None
        if "was java.lang.NullPointerException" in content:
            content = content[:content.find("{\n  \"code\" : 500,\n")]
            offset_error = int(navigation_link[navigation_link.find("offset=") + 7:])
        data = json.loads(content)
        if offset_error:
            navigation_link = "https://pure.spbu.ru/ws/api/522/awards?size=250&offset={}".format(offset_error + 250)
```