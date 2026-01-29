Tento útok fungoval, protože se při spuštění docker image změní uživatel z root na student pomocí su.
Ale protože je výchozí uživatel root, tak veškeré příkazy spuštěné pomocí docker exec jsou spuštěné jako root.
Jako administrátor bych změnila default usera v dockerfileu, třeba na nobody nebo jiný uživatel bez systémových práv.
