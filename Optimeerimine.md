Optimeerimisel kasutasime GTmetrix'i. Sai tehtud logo pakkimist väiksemaks ja veel skriptide lisamine footer'isse. See tähendab seda, et skriptid laetakse ära viimasena, mis kiirendab lehekülje laadimist. Samuti kiirendab laadimist pildi kokkupakkimine. Samuti sai mõned CSS failid kokku pandud, et pole eraldi.  

Lõpptulemus:  
Parandasime avalehe laadimise aega 0.8 sekundi võrra. Samuti saime kogu lehekülje suurust väiksemaks 29KB võrra. Requestide arv suurenes kuidagi 1 võrra, see tuli pärast defer kasutamist. Lõpptulemusel PageSpeed skoor paranes 5% ja YSlow skoor 1%.  

Algus:
![1.](https://i.imgur.com/cOISuLW.png)  

Logo pakkimisel ja skriptide viimine footer'isse tulemus - Lehe laadimine kiirenes 0.4 sekundit ja kogu lehekülje suurus vähenes:
![2.](https://i.imgur.com/TfdwZ4Z.png)  

Viisime footer'isse ka kaardi css laadimise. Lehe laadimine 1.1 sekundi peale, mis on juba väga hea.
![3.](https://i.imgur.com/Hlam5jE.png)  

Defer kaudu javascripti edasi lükkamine. Kogu lehekülje suurus suurenes, aga GTmetrix skoor on nüüd 92 ja A. YSlow skoor vähenes.
![4.](https://i.imgur.com/NV2cSv6.png)

Osa CSS failidest panime kokku. Parandas GTmetrix skoori oluliselt.
![5.](https://i.imgur.com/X8OeYQu.png)  
