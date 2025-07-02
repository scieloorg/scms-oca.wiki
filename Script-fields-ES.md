

total_citations_2019_2022:

```painless
long total = 0;
if (doc.containsKey('counts_by_year.2019') && !doc['counts_by_year.2019'].empty) total += doc['counts_by_year.2019'].value;
if (doc.containsKey('counts_by_year.2020') && !doc['counts_by_year.2020'].empty) total += doc['counts_by_year.2020'].value;
if (doc.containsKey('counts_by_year.2021') && !doc['counts_by_year.2021'].empty) total += doc['counts_by_year.2021'].value;
if (doc.containsKey('counts_by_year.2022') && !doc['counts_by_year.2022'].empty) total += doc['counts_by_year.2022'].value;
return total;

```

sum_citations_until_2022

```painless
long total = 0; if (doc.containsKey('publication_year') && !doc['publication_year'].empty && doc['publication_year'].value >= 2019 && doc['publication_year'].value <= 2022) { if (doc.containsKey('counts_by_year.2019') && !doc['counts_by_year.2019'].empty) { total += doc['counts_by_year.2019'].value; } if (doc.containsKey('counts_by_year.2020') && !doc['counts_by_year.2020'].empty) { total += doc['counts_by_year.2020'].value; } if (doc.containsKey('counts_by_year.2021') && !doc['counts_by_year.2021'].empty) { total += doc['counts_by_year.2021'].value; } if (doc.containsKey('counts_by_year.2022') && !doc['counts_by_year.2022'].empty) { total += doc['counts_by_year.2022'].value; } } return total;
```

sum_citations_until_2023

```painless
long total = 0; if (doc.containsKey('publication_year') && !doc['publication_year'].empty && doc['publication_year'].value >= 2020 && doc['publication_year'].value <= 2023) { if (doc.containsKey('counts_by_year.2020') && !doc['counts_by_year.2020'].empty) { total += doc['counts_by_year.2020'].value; } if (doc.containsKey('counts_by_year.2021') && !doc['counts_by_year.2021'].empty) { total += doc['counts_by_year.2021'].value; } if (doc.containsKey('counts_by_year.2022') && !doc['counts_by_year.2022'].empty) { total += doc['counts_by_year.2022'].value; } if (doc.containsKey('counts_by_year.2023') && !doc['counts_by_year.2023'].empty) { total += doc['counts_by_year.2023'].value; } } return total;
```


sum_citations_until_2024

```painless
long total = 0; if (doc.containsKey('publication_year') && !doc['publication_year'].empty && doc['publication_year'].value >= 2021 && doc['publication_year'].value <= 2024) { if (doc.containsKey('counts_by_year.2021') && !doc['counts_by_year.2021'].empty) { total += doc['counts_by_year.2021'].value; } if (doc.containsKey('counts_by_year.2022') && !doc['counts_by_year.2022'].empty) { total += doc['counts_by_year.2022'].value; } if (doc.containsKey('counts_by_year.2023') && !doc['counts_by_year.2023'].empty) { total += doc['counts_by_year.2023'].value; } if (doc.containsKey('counts_by_year.2024') && !doc['counts_by_year.2024'].empty) { total += doc['counts_by_year.2024'].value; } } return total;
```

total_citations_2020_2023

```painless
long total = 0; if (doc.containsKey('counts_by_year.2020') && !doc['counts_by_year.2020'].empty) total += doc['counts_by_year.2020'].value; if (doc.containsKey('counts_by_year.2021') && !doc['counts_by_year.2021'].empty) total += doc['counts_by_year.2021'].value; if (doc.containsKey('counts_by_year.2022') && !doc['counts_by_year.2022'].empty) total += doc['counts_by_year.2022'].value; if (doc.containsKey('counts_by_year.2023') && !doc['counts_by_year.2023'].empty) total += doc['counts_by_year.2023'].value; return total;	
```

total_citations_2021_2024

```painless
long total = 0; if (doc.containsKey('counts_by_year.2021') && !doc['counts_by_year.2021'].empty) total += doc['counts_by_year.2021'].value; if (doc.containsKey('counts_by_year.2022') && !doc['counts_by_year.2022'].empty) total += doc['counts_by_year.2022'].value; if (doc.containsKey('counts_by_year.2023') && !doc['counts_by_year.2023'].empty) total += doc['counts_by_year.2023'].value; if (doc.containsKey('counts_by_year.2024') && !doc['counts_by_year.2024'].empty) total += doc['counts_by_year.2024'].value; return total;
```