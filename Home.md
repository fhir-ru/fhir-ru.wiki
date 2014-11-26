**AdverseReaction** - нежелательная побочная реакция

**Alias**- альтернативное имя

(resource) **bundle** - комплект ресурсов

**Child elements** - элементы-потомки
_Every element in a resource may have extension child elements to represent additional information that is not part of the basic definition of the resource. - Каждый элемент ресурса может иметь несколько элементов(-потомков) <extesion> для представления дополнительной информации, не входящей в базовое определение ресурса (basic definition of the resource)._

**Clinical Observation** - клиническое наблюдение

**Clinical Notes** - медицинские записи ????

**code systems** - кодовые системы

**compartment** - логический модуль

**Concept** (CodableConcept) - концепт, кодируемый концепт

**conformance** - соответствие

**Clinical encounter** - (любое) взаимодействие поставщика медицинских услуг и пациента (в медицинских целях)
_Resources that provide core clinical record keeping - focused on the content of the provider/patient encounter. - Ресурсы, которые обеспечивают ведение основного клинического учета и сосредоточены на непосредственном взаимодействии поставщика медицинских услуг и пациента_ (https://fhir-ru.github.io/clinical.html)

Clinical Trial - клинические испытания

**Defined type** - определенный тип, заданный тип
_The value[x] element has the [x] replaced with the title-cased name of one of the defined types and the contents as defined for that type. _

**Diagnostic Report** - отчет о диагностическом обследовании

**Discharge Summary** - выписной эпикриз? (эпикризы бывают еще этапные, переводные) fhir-svn\source.ru\condition\condition-spreadsheet.xml clinical.html

**Documentation Index** - Индекс документации

**Domain** - предметная область (напр., в здравоохранении), домен

**EHR** - Electronic Health Record - электронная персональная медицинская запись (ЭПМЗ)
_ГОСТ Р 52636-2006 ЭЛЕКТРОННАЯ ИСТОРИЯ БОЛЕЗНИ_
_http://www.resortsoft.ru/publications/gost52636.html_

**Extension** - расширение, элемент <extension>

**Extensibility** - расширяемость (возможность расширения). _Extensibility is a fundamental part of the design of this specification. - (смысловой перевод) Возможность использования расширений - одна из основных особенностей стандарта FHIR._

**FamilyHistory** - семейный анамнез

**FHIR Management Group** - Координационная группа проекта FHIR (FGM)

**formal definition** - формальное описание, Формализованное описание

**Formal Definitions** - Формальные определения

**Framework** - 1) методология (framework standard - стандартизированная методология). <br>_FHIR is a framework standard that defines a common way to solve healthcare problems and provides a set of resources that can be used in many different ways. - FHIR представляет собой стандартизованную методологию, определяющую единый способ решения проблем в здравоохранении c помощью набора ресурсов, используемых различными способами._
<br> 2) 

**Glossy** - буклет

**human-readable** - человекочитаемый

**Implementation assistance** - Помощь в реализации

**Informative** - для ознакомления

**Jurisdictions** - страны и территории (across jurisdictions - в странах и территориях)
_* This exchange specification is based on generally agreed common requirements across healthcare - covering many jurisdictions, domains, and different functional approaches._
_* Данная спецификация информационного обмена основывается на общих согласованных требованиях здравоохранения, учитывает различные функциональные подходы, соответствует предметным областям и реалиям стран и территорий мира._

**List of Resources** - перечень ресурсов

**Mandatory (atribute)** - Обязательный (атрибут). _The **url** is a mandatory attribute / property. - **url** - это обязательный атрибут / свойство_

**Medical device** - медицинские изделия (ГОСТ Р ИСО 14971-2006)

**Medication Administration** - введение лекарственных средств

**Medication Dispense** - выдача лекарственного средства (конкретному пациенту)

**Modificator** - элемент смены значения, модификатор

**Narrative** - описательная часть ресурса [описание, комментарий, примечание (к программе), описательная часть (документа)]

**Negation** - отрицание (логическая функция) - 

**Note** - примечание

**order** - заказ

**Outstanding issues** - неразрешенные вопросы

**problem** - проблема со здоровьем / проблема, связанная со здоровьем (МКБ - международная классификация болезней и проблем связанных со здоровьем)

**Qualifier** - уточняющий элемент. _Typically, this means information that qualifies or negates the primary meaning of the element that contains it. - Обычно, это означает, что элемент "extension" выполняет логическую функцию отрицания (negation) или уточняет (qualifier) значение родительского элемента._

**seamles information exchahge** - беспрепятственный обмен информацией

**Summary Statement** - итоговое заключение fhir-svn\source.ru\condition\condition-spreadsheet.xml clinical.html

**terminology binding** - терминологическая привязка

**time slot** - временной интервал

**Value Sets** - наборы значений (Value Sets)

**Version History** - журнал версий

**vocabulary** - справочник

**warning dialog box** - диалоговое окно с предупреждением

### На обсуждение:
**authorizing prescription** - предписание (лекарственного средства) ?
(https://fhir-ru.github.io/clinical.html, medicationadministration\medicationadministration-spreadsheet.xml)

**Use Case** - Сценарий использования, вариант использования, прецедент или же пользовательский сценарий
use case - клинический сценарий?
<br>Eugene: _Я думаю, что перевод может отличаться, в зависимости от контекста. Скажем, иногда по смыслу ясно, что речь идет о конкретном scenario (т.е. конкретная ситуация, которая может произойти в здравоохранении), но используется use case. Вспоминается из менеджмента use case approach - прецедентный подход к решению задач, т.е. основанный на реальных ситуациях прошлого и найденных для них решений. А иногда речь идет о сценарии использования (use case). Т.е. надо по ситуации смотреть_

### Медицинские термины (нужно согласование с мед. специалистом):

**Care Plan** - план ухода (за пациентом) 
(http://sestrinskoe-delo.ru/etapi-sestrinskogo-protsessa/tretiy-etap-sestrinskogo-protsessa)

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
**Medical (Clinical) Condition** - клиническое заболевание (http://universal_en_ru.academic.ru/702446/clinical_condition). _В соответствии с Free Medical Dictionary (http://medical-dictionary.thefreedictionary.com/medical+condition), Medical (Clinical) Condition - это заболевание, недомогание или травма, а также физиологическое, умственное или психологическое **заболевание (condition)** или расстройство (A disease, illness or injury; any physiologic, mental or psychological condition or disorder). 
McGraw-Hill Concise Dictionary of Modern Medicine  дает следующее определение - _A disease, illness, or injury (Medical practice) Any condition–eg, physiologic, mental, or psychologic conditions or disorders–eg, orthopedic, visual, speech, or hearing impairments, cerebral palsy, epilepsy, muscular dystrophy, multiple sclerosis, CA, CAD, DM, mental retardation, emotional or mental illness, specific learning disabilities, HIV disease, TB, drug addiction, alcoholism_
<br>Вопрос команде знатоков: **Можем ли мы говорить о том, что "condition" - это во всех случаях "заболевание"?** 
<br>McGraw-Hill Concise Dictionary of Modern Medicine  дает следующее определение - _A disease, illness, or injury (Medical practice) Any condition–eg, physiologic, mental, or psychologic conditions or disorders–eg, orthopedic, visual, speech, or hearing impairments, cerebral palsy, epilepsy, muscular dystrophy, multiple sclerosis, CA, CAD, DM, mental retardation, emotional or mental illness, specific learning disabilities, HIV disease, TB, drug addiction, alcoholism_
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
**Practitioner** - 1) определение Merriam-Webster Medical Dictionary: _"one who practices a profession and especially medicine" - человек, практикующий в определенной профессии, в частности в медицине_ <br>
2) определение businessdictionary.com: _Individual accredited, licensed, and/or registered as a health professional upon meeting the specified requirements. - Лицо, аккредитованное, лицензированное и / или имеющее регистрацию специалиста в области здравоохранения при соответствии установленным критериям_
_****МОЖНО ЛИ ПЕРЕВОДИТЬ "PRACTITIONER" КАК "ВРАЧ"?****_
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 