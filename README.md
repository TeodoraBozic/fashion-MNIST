# Fashion-MNIST Classification with PyTorch

## O projektu

Ovaj projekat predstavlja moje upoznavanje sa PyTorch bibliotekom i prolazak kroz osnovne faze razvoja, treniranja i evaluacije neuronskih mreza na primeru Fashion-MNIST skupa podataka.

Iako su ulazni podaci slike, u skladu sa specifikacijom zadatka fokus je na potpuno povezanim neuronskim mrezama (MLP), a ne na konvolucionim neuronskim mrezama (CNN).

## Pristup izradi projekta

Prvi deo projekta posvecen je upoznavanju sa PyTorch sintaksom, analizi i pripremi podataka, implementaciji linearnog baseline modela i osnovne MLP mreze, kao i razumevanju procesa treniranja, validacije i evaluacije.

Drugi deo projekta posvecen je eksperimentisanju sa hiperparametrima:

- Learning rate i batch size
- Dropout i weight decay
- Dubina i sirina neuronske mreze
- Broj epoha i early stopping

Hiperparametre sam menjala postepeno i kontrolisano kako bih bolje razumela njihov pojedinacni uticaj na ponasanje modela. Cilj nije bio samo pronalazenje najbolje kombinacije, vec i razumevanje razloga zbog kojih odredjene promene dovode do boljih ili losijih rezultata.

Uz vise racunarskih resursa, isprobala bih i standardne tehnike optimizacije hiperparametara, poput Random Search-a ili Bayesian Optimization-a.

Rezultati eksperimenata prikazani su tabelarno i graficki, uz analizu metrika, vremena treniranja i broja parametara modela.

## Rezultati

Kao osnovni kriterijum za izbor najboljeg modela koristila sam minimalni validation loss.

| Metrika             | Linearni baseline | Finalni MLP |
| ------------------- | ----------------: | ----------: |
| Validation accuracy |            86.08% |      90.98% |
| Validation loss     |            0.4171 |      0.2549 |
| Test accuracy       |            83.44% |      89.40% |

Finalni model ima arhitekturu:

`784 → 512 → 256 → 128 → 10`

- Broj parametara: 567,434
- Najbolja epoha: 22
- Test Macro-F1: 0.8937

Tacnost na test skupu je za 1.58 procentnih poena niza u odnosu na validacioni skup. Ovakvo odstupanje nije neocekivano i ukazuje na relativno dobru generalizaciju modela.

U odnosu na linearni baseline, ostvareno je poboljsanje tacnosti na test skupu od 5.96 procentnih poena.

## Zakljucci

Tokom eksperimenata primetila sam da je za ovaj problem povecanje sirine mreze imalo veci pozitivan uticaj od povecanja njene dubine.

Iako sam se pri izboru modela dosledno drzala kriterijuma minimalnog validation loss-a, u pojedinim eksperimentima ostaje prostor za diskusiju o tome da li ostvareno poboljsanje opravdava povecanje broja parametara i vremena treniranja.

Poredjenjem sa javno dostupnim rezultatima na [zvanicnom Fashion-MNIST repozitorijumu](https://github.com/zalandoresearch/fashion-mnist), moze se zakljuciti da je ostvarena tacnost od oko 90% konkurentna rezultatima MLP modela. Za znacajnije poboljsanje performansi bilo bi smisleno koristiti arhitekture koje bolje iskoriscavaju prostorne karakteristike slike, poput CNN mreza.

U daljem radu isprobala bih dodatne kombinacije sirine skrivenih slojeva, veci broj epoha i sistematicnije tehnike optimizacije hiperparametara.

Detal
