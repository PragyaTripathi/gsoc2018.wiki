# Ideas

## Wazimap

[Wazimap] (https://wazimap.co.za/) is a fork of [CensusReporter] (https://censusreporter.org) project which was funded by a Knight News Challenge grant. CensusReporter project makes it easier for journalists to write stories using Census data. Wazimap is built and maintained by [Code for South Africa] (http://code4sa.org/). Other implementations include [Wazimap Kenya] (https://kenya.wazimap.org/) and [Wazimap South Africa] (https://wazimap.co.za), the first Wazimap implementation. All of these tools are completely open source.

[NepalMap] (http://nepalmap.org) is a project of Code for Nepal, which is based on Wazimap, to make data more accessible and understandable to the general public. NepalMap uses data from [Central Bureau of Statistics] (http://www.cbs.gov.np/), and other official sources, to create user-friendly data visualizations on key demographic issues.


### Project 1: Localization (l10n)/Internationalization(i18n) for CensusReporter Data:

#### Brief explanation
CensusReporter tool does not have a built-in localization or internationalization support. The default language supported by CensusReporter is English and this limits our user base. The goal of this project is to implement localization feature in CensusReporter using a scalable solution.

#### Expected results
CensusReporter should be able to work with data sources that have data in non English (non Latin) data sources. In addition to this CensusReporter should allow building visualization that have labels/facts and figures in a language apart from English based on a localization file.

#### Knowledge Prerequisite
Python, Django, PostgreSQL, JavaScript.

#### Mentor
To be decided

### Project 2: TimeLine Data Support in CensusReporter

#### Brief explanation
The CensusReporter toolkit in its current form does not provide a good way to represent data that changes over a period of time. It’d be great if CensusReporter had the feature to represent data from different years in a “Timeline” oriented way.  One potential way of doing this is  as TimelineJS based module addon on the CensusReporter data. 

#### Expected results
The TimelineJS plugin would read the data from the CensusReporter API with date and time information and render it in a timeline form.

#### Knowledge Prerequisite
JavaScript, Python, Django, CSS

#### Mentor
To be decided

### Project 3: Tabula Plugin for CensusReporter

#### Brief explanation
CensusReporter in its current form does not allow taking in data from PDFs. This is a big pain point as a lot of government data is in the form of PDF documents. While tools like Tabula exist that take in the data from a PDF and can export it to CSV, doing so manually to have the data in CensusReporter is hard. 
Adding a new module in CensusReporter that could take in a PDF file and add its data to a desired table/visualization would be a great way to make data imports easier.

#### Expected results
CensusReporter users should be able to add PDF data to a CensusRepoter data source without any particular programming knowledge (ie a nice interface that allows data imports from PDF). This can be built on top of Tabula.

#### Knowledge Prerequisite
Python, JavaScript, CSS, Shell

#### Mentor
To be decided

## CitySDK

### Project 1: Implement CitySDK for Developing Countries

#### Brief explanation 
The CitySDK is a collaboration between the US Census Bureau, the Department of Commerce, HUD, USDA, and other agencies in the federal government. The goal of the project was  to support civic innovation (through the efforts like Code for America) and streamline the development of applications that use open data. It was originally created in a 12-week sprint, to help the US Census Bureau launch it’s first ever open source project. 
Inspired by this, we aim to extend CitySDK, allowing nations like Nepal to easily create an instance of CitySDK based on their local data sources. This means adding in things like the ability to bootstrap from new data sources and supporting localized (Unicode) based data items.

#### Expected results 
A new instance of CitySDK should be able to bootstrap from data sources for newer countries, as opposed to operating only the US data sources.
The CitySDK API should be able to work with data that contains Unicode data items.

#### Knowledge Prerequisite
JavaSscript,

#### Mentor
To be decided

## Apertium

### Project 1: Open Source machine translation for EN-NE pair using Apertium toolkit.

#### Brief explanation
Apertium is a free/open-source rule-based machine translation platform. It is free software and released under the terms of the GNU General Public License. While the platform was originally developed to facilitate machine translation between related language pairs it has evolved to support various other language pairs too.
In 2011, with the development of a Nepali morphological analyzer, the work was started to pave the way to write an end to end English to Nepali machine translation system using Apertium. However over the years, due to lack of contributors, the project was abandoned. We aim to revive the project and complete the task of building the end to end machine translation system using Apertium for the English/Nepali language pair.
Interested students would need to have a good understanding of the two languages Nepali and English. The work would involve following the examples of the work done in other Devanagari script based languages that follow similar grammatical structures. Students can get in touch with the mentors on the IRC channel or mailing list to get started.  

#### Expected results
Come up with a working implementation of English to Nepali (EN/NE) language pair.

#### Knowledge Prerequisite
Unlike most projects, this project would require the students to know basic Nepali language grammar beforehand. We would provide the necessary mentorship on the linguistic aspects as well as the tools and Apertium platform.
Programming language/tools required: C++, Shell, Python
Repository: https://sourceforge.net/p/apertium/svn/HEAD/tree/incubator/apertium-ne-en/ 

#### Mentor:
Aish Raj Dahal (@aishraj on IRC, #codefornepal on #freenode)

## Lekhani Keyboard
### Project 1: Support for Other Nepali Languages

#### Brief explanation
Lekhanee Android is a soft keyboard for Nepali languages for Android. This project is based on indic-keyboard which in turn is based on AOSP's LatinIME package. The keyboard currently supports [Devanagari] (https://en.wikipedia.org/wiki/Devanagari) script. This project is about adding extending keyboard support for other scripts like [Ranjana] (https://en.wikipedia.org/wiki/Ranjana_alphabet) and [Tirhuta] (https://en.wikipedia.org/wiki/Tirhuta). 

#### Expected results
Keyboard with support for Ranjana and Tirhuta scripts.

#### Knowledge Prerequisite
Java, Python, Android development

#### Mentor
Prasanna Suman

## [Quillpad] (http://www.quillpad.in/index.html#.Wjb6SzeIZXI)
### Project 1: Build an API to interface with Quillpad
#### Brief explanation
Quillpad is a predictive transliteration tool for Indic languages. It currently supports Hindi, Nepali, Bengali, Marathi, Tamil, Telugu, Malyalam, Kannada, Punjabi, Bengali, and Gujrati. We aim to build an API interface for Quillpad to integrate with android platform.

#### Expected results
API interface to import Quillpad into android platform

#### Knowledge Prerequisite
Python, Android development 

#### Mentor
To be determined

## Project 2: Predictive transliteration model using recurrent neural networks
#### Brief explanation
Quillpad is a predictive transliteration tool for Indic languages. It currently supports Hindi, Nepali, Bengali, Marathi, Tamil, Telugu, Malyalam, Kannada, Punjabi, Bengali, and Gujrati. The underlying predictive model is currently based on decision trees. We propose building a predictive model based on recurrent neural network for English to Nepali.

#### Expected results
Train a standard tf-seq-2-seq model for character level transliteration from English to Nepali and add it to Quillpad

#### Knowledge Prerequisite
Students should know basic Nepali language grammar and phonetics. Students will also need to be familiar with using tensorflow framework, and python to preprocess corpus and train the network. We would provide necessary mentorship on linguistic aspects, as well as tensorflow framework.

#### Mentor
Shreyasha Paudel

## [Tesseract] (https://github.com/tesseract-ocr/tesseract/wiki/TrainingTesseract-4.00)

### Project 1: Create Tesseract 4.00 OCR models for non-mainstream Nepalese scripts
#### Brief explanation
Currently Tesseract OCR only supports Devanagari script used widely in Nepal. Nepal has many indigenous languages and a majority of these scripts aren’t covered by Tesseract OCR. Tesseract is a widely known and popular open source OCR engine. By contributing trained language models to it, we would be opening possibilities of translating and digitizing texts written in indigenous languages used in Nepal. Tesseract 4.00 uses recurrent neural network (LSTM) based OCR engine in order to provide high accuracy. However, Neural Networks require significantly more training data and optimization in order to prevent overfitting. 

#### Expected Results
The students involved with the project will be doing following things for each script:
1. Prepare training text.
1. Render text to image + box file. (Or create hand-made box files for existing image data.)
1. Make unicharset file. (Can be partially specified, ie created manually).
1. Make a starter traineddata from the unicharset and optional dictionary data.
1. Run tesseract to process image + box file to make training data set.
1. Run training on training data set.
1. Repeat 1-6 and fine tune the parameters of RNN till > 90% training  accuracy is achieved.
1. Combine data files and commit to Tesseract OCR repo for different scripts. 

#### Knowledge Prerequisite
In order to train Tesseract models, one doesn’t need to understand Neural Nets, but it may help in understanding different training options and fine-tuning parameters. The mentors can help to onboard the team with high level understanding.

#### Mentor
Pragya Tripathi
