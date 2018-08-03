# Пакет для MODX Revolution.
1. Позволяет используя composer распространять пакеты MODX.
При наличии файла modx.json может:
* Создание Ресурсов (страниц сайта) из файла настроек
особенности: 

parent - указывается uri, а не код
При isfolder=1, uri будет иметь на конце символ /, при отсутствии его в файле modx.json
Пример файла:
{  
`  "category": "demo1-autoload",`  
  `"core_path": "{core_path}vendor/demo1/autoload/",`  
  `"install": {`  
    `"resources": {`  
      `"demo/": {`  
        `"template" : 0,`  
        `"pagetitle": "demo",`  
        `"published": "0",`  
        `"hidemenu": "1",`  
        `"isfolder": "1",`  
        `"alias": "demo"`  
      `},`  
      `"demo/demo-finc": {`
        `"parent": "demo",`
        `"pagetitle": "demo-finc",`
        `"published": "1",`
        `"hidemenu": "1",`
        `"alias": "demo-finc"`
      `},`
      `"demo/demo-finc2": {`
        `"parent": "demo",`
        `"pagetitle": "demo-finc2",`
        `"published": "1",`
        `"hidemenu": "1",`
        `"alias": "demo-finc2"`
      `}`
    `},`
    `"systemSetting": {`
      `"aaaaaa-demo-finc": "aaaaa"`
    `}`
  `},`
  `"uninstall": {`
    `"resources": ["demo/demo-finc2"],`
    `"systemSetting": {`
      `"aaaaaa-demo-finc": "bbbbbbb"`
    `}`
  `}`
`}`
