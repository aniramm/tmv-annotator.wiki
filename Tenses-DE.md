# TMV values for German

## Indicative mood
* **present**: Präsens
  * sie arbeitet (active) / es wird verkauft (passive)
* **perfect**: Perfekt
  * ich habe gearbeitet (active) / es ist verkauft worden (passive)
* **imperfect**: Präteritum
  * ich arbeitete (active) / es wurde verkauft (passive)
* **pluperfect**: Plusquamperfekt
  * ich hatte gearbeitet (active) / es war verkauft worden (passive)
* **futureI**: Futur I
  * ich werde arbeiten (active) / es wird verkauft werden (passive)
* **futureII**: Futur II
  * ich werde gearbeitet haben (active) / es wird verkauft worden sein (passive)

## Subjunctive
* **konjunktivI**: Konjunktiv I (subjunctive present)
  * present
    * er arbeite (active) / es werde verkauft (passive)
  * past
    * er habe gearbeitet (active) / es sei verkauft worden (passive)
  * futureI
    * er werde arbeiten (active) / es werde verkauft werden (passive)
  * futureII
    * er werde gearbeitet haben (active) / es werde verkauft worden sein (passive)
* **konjunktivII**: Konjunktiv II (subjunctive past)
  * present
    * er käme; er würde arbeiten (active) / es würde verkauft (passive)
  * past
    * er hätte gearbeitet (active) / es wäre verkauft worden (passive)
  * futureI
    * _does not exist_ / es würde verkauft werden (passive)
  * futureII
    * er würde gearbeitet haben (active) / es würde verkauft worden sein (passive)
## Rules

## Modal verbs
The use of modals enlarges considerably the set of possible TMV patterns in German. For example, present tense in active voice is usually built with a single finite verb. If, however, a modal verb is used, present tense is built with a complex VC which consists of a finite modal verb and an infinitive main verb, e.g. _ich arbeite_ (present active) vs. _ich muss arbeiten_ (present active with modal). 

The pattern _finite verb + infinitive_ corresponds to the German future tense (Futur I), e.g. _ich werde arbeiten_. In this particular case, the information about the POS tag of the finite verb helps to distinguish between the different TMV values: _VAFIN+V.INF_ -> futureI/active (_ich werde arbeiten_) vs. _VMFIN+V.INF_ -> present/active (_ich muss arbeiten_).

Modals also change the general patterns of the past tenses. Perfekt, for example, is usually built with the auxiliary _sein/haben_ and a participle, i.e. _VAFIN+V.PP_. Perfekt with a modal changes this pattern to _VAFIN+V.INF+VMINF_ (e.g. _ich habe arbeiten können_). 

Some of the TMV values do not have a single, unique pattern (POS sequence), but a few of them. Rule-based derivation of TMV needs to enumerate all of these possibilities and in many cases additionally use the lexical information to decide on TMV. The Perfekt pattern with modal, for example, is the same as the Futur I pattern with modal: _VAFIN+V.INF+VMINF_ -> _ich werde arbeiten können_ (futureI/active) vs. _ich habe arbeiten können_ (perfect/active). The lexical information about the finite verb (i.e. _werden_ for future vs. _haben_ for past) makes the distinction between the tenses possible.

## Useful references
* [Overview of German tenses (in German)](http://deutschdrang.com/dir/wp-content/uploads/2013/02/tenses.jpg)
