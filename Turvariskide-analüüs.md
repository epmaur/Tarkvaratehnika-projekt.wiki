Väljad, kuhu kasutaja saab sisestada kuulutuse kohta andmeid, on kontrollimata.
Kuulutuse lisamisel saab textarea'sse sisestada scripti, mis lisatakse ka andmebaasi, aga scripti ei käivitada, seega ei kujuta see endast mingit ohtu. 

Kasutajate registreerimist hetkel ei ole ning kasutaja turvalisust kontrollida ei saa.

Sql injectionit on põhimõtteliselt võimalik teha kaarti valides, aga kuna kõik kaardid on nagunii kasutaja jaoks avalik info, siis ei oleks sellel injectionil väga mõtet ja ei kujuta endast samuti mingit ohtu.

Hetkel on pildi lisamine lahendatud nii, et kuvatakse ainult pildiformaadis failid, aga andmebaasi sisestatakse ka muu laiendiga failid. Selle vea saame ära parandada. Samuti ei ole andmebaasi installitud viirusetõrjet, seega ei ole andmebaas viiruste eest kaitstud.