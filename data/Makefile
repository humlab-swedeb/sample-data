# 
SHELL := /bin/bash

# include env from current working folder (i.e. from which this Makefile is included)

# DATA_FOLDER=.
# PARLACLARIN_MODE=skip
# TAGGING_MODE=skip
# WORD_FREQUENCY_MODE=skip

include $(shell pwd)/.env

PYRIKSPROT_FOLDER=/home/roger/source/welfare-state-analytics/pyriksprot
PYRIKSPROT_TAGGER_FOLDER=/home/roger/source/welfare-state-analytics/pyriksprot_tagger
PENELOPE_FOLDER=/home/roger/source/penelope
# Leave these blank if tools are installed in the current environment
PENELOPE_RUN=poetry --project $(PENELOPE_FOLDER) run 
PYRIKSPROT_RUN=poetry --project $(PYRIKSPROT_FOLDER) run
#PYRIKSPROT_RUN=
PYRIKSPROT_TAGGER_RUN=poetry --project $(PYRIKSPROT_TAGGER_FOLDER) run
SWEDEB_API_FOLDER=/home/roger/source/swedeb/swedeb-api
SWEDEB_API_RUN=uv run --project $(SWEDEB_API_FOLDER)
BOOTSTRAP_CORPUS_PROCESSES ?= 8

ifndef GLOBAL_FOLDER
$(error environment variable GLOBAL_FOLDER must be defined in .env)
endif

ifndef GLOBAL_CORPUS_FOLDER
$(error environment variable GLOBAL_CORPUS_FOLDER must be defined in .env)
endif

ifndef METADATA_VERSION
$(error environment variable METADATA_VERSION must be defined in .env)
endif

ifndef PROJECT_NAME
PROJECT_NAME :=  $(shell basename $(dir $(abspath $(word $(words $(MAKEFILE_LIST)),$(MAKEFILE_LIST)))))
endif

ifndef CWB_REGISTRY_FOLDER
CWB_REGISTRY_FOLDER := $(shell pwd)/$(CORPUS_VERSION)/registry
endif

ifndef CWB_REGISTRY_ENTRY
# use the project name to create a CWB registry entry name (lowercase)
LOWER_PROJECT_NAME := $(shell X="$(PROJECT_NAME)"; echo $${X^^^})
CWB_REGISTRY_ENTRY := riksprot_$(LOWER_PROJECT_NAME)_$(CORPUS_VERSION)
CWB_REGISTRY_ENTRY := $(subst .,,$(CWB_REGISTRY_ENTRY))
CWB_REGISTRY_ENTRY := $(subst -,_,$(CWB_REGISTRY_ENTRY))
endif

CWB_CORPUS_NAME := $(shell X="${CWB_REGISTRY_ENTRY}"; echo $${X^^})
CWB_TARGET_FOLDER=`pwd`/$(CORPUS_VERSION)/cwb

.PHONY: dataset dataset-temp parlaclarin-corpus metadata speech-index word-frequencies tag-protocols tagged-speech-corpora text-corpora
.PHONY: dtm-corpora vrt-data copy-swedeb-global cwb-data cwb-data-manual-compress cwb-info clean

CONFIG_FILENAME=opts/config_$(CORPUS_VERSION)_$(METADATA_VERSION).yml
CORPUS_FOLDER=$(CORPUS_VERSION)/riksdagen-records
METADATA_FILENAME=metadata/riksprot_metadata.$(METADATA_VERSION).db
METADATA_OPTIONS=--force

info:
	@echo "info: generating $(CORPUS_VERSION) data"
	@echo "info:    project:                 $(PROJECT_NAME)"
	@echo "info:    corpus version:          $(CORPUS_VERSION)"
	@echo "info:    global corpus folder:    $(GLOBAL_CORPUS_FOLDER)"
	@echo "info:    corpus folder:           $(CORPUS_FOLDER)"
	@echo "info:    metadata version:        $(METADATA_VERSION)"
	@echo "info:    metadata filename:       $(METADATA_FILENAME)"
	@echo "info:    metadata options:        $(METADATA_OPTIONS)"
	@echo "info:    config filename:         $(CONFIG_FILENAME)"
	@echo "info:    parlaclarin mode:        $(PARLACLARIN_MODE)"
	@echo "info:    metadata mode:           $(METADATA_MODE)"
	@echo "info:    tagging mode:            $(TAGGING_MODE)"
	@echo "info:    word frequency mode:     $(WORD_FREQUENCY_MODE)"
	@echo "info:    CWB registry folder:     $(CWB_REGISTRY_FOLDER)"
	@echo "info:    CWB registry entry name: $(CWB_REGISTRY_ENTRY)"
	@echo "info:    CWB corpus name:         $(CWB_CORPUS_NAME)"
	@echo "info:    CWB target folder:       $(CWB_TARGET_FOLDER)"


buggen: text-corpora dtm-corpora vrt-data cwb-data cwb-data-manual-compress

all: dataset vrt-data cwb-data cwb-data-manual-compress

dataset: parlaclarin-corpus metadata word-frequencies tag-protocols speech-index tagged-speech-corpora text-corpora dtm-corpora bootstrap-corpus copy-metadata-db

config: $(CONFIG_FILENAME)
	@echo "info: config file $(CONFIG_FILENAME) generated"

clean:
	@rm -rf $(CORPUS_VERSION)

reset-corpus-folder:
	@mkdir -p $(CORPUS_FOLDER) && rm -rf $(CORPUS_FOLDER)

reset-metadata-folder:
	@rm -rf metadata/$(METADATA_VERSION)
# 	@perl -MCWB -e 'print $CWB::VERSION,"\n"'

rsync-to-global:
	@echo "info: syncing $(CORPUS_VERSION) /data/swedeb/$(CORPUS_VERSION)/"
	@rsync -av --delete $(CORPUS_VERSION)/ /data/swedeb/$(CORPUS_VERSION)/
	@rsync -av --delete metadata/$(METADATA_VERSION)/ /data/swedeb/metadata/$(METADATA_VERSION)/
	@rsync -av --delete $(METADATA_FILENAME) /data/swedeb/$(METADATA_FILENAME)

tools:
	@echo "info: install CWB Core:"
	@echo " wget -O cwb-3.5.0-src.tar.gz https://master.dl.sourceforge.net/project/cwb/cwb/cwb-3.5/source/cwb-3.5.0-src.tar.gz?viasf=1" 
	@echo " tar xvf cwb-3.5.0-src.tar.gz"
	@echo " cd cwb-3.5.0-src"
	@echo " sudo ./install-scripts/install-linux"
	@echo "info: install CWB/Perl toolkit:"
	@echo " curl -L https://cpanmin.us | perl - --sudo App::cpanminus' to install cpanminus"
	@echo " sudo cpan install CWB"

####################################################################################################
# Generate config file
####################################################################################################

$(CONFIG_FILENAME): .env
	@$(PYRIKSPROT_RUN) make-config \
		--corpus-version $(CORPUS_VERSION) \
		--metadata-version $(METADATA_VERSION) \
		--root-folder . \
		--corpus-folder $(CORPUS_FOLDER) \
		--stanza-datadir /data/sparv/models/stanza $(CONFIG_FILENAME)


####################################################################################################
# Generate parlaclarin corpus
####################################################################################################

.PHONY: parlaclarin-corpus reset-corpus-folder
parlaclarin-corpus: config reset-corpus-folder
	@echo "info: generating parlaclarin & metadata..."
	@echo "info:    target: $(CORPUS_FOLDER)"
	@echo "info:    script: pyriksprot.scripts.subset-corpus:main"
	@echo "info:      mode: $(PARLACLARIN_MODE)"
	@if [ "$(PARLACLARIN_MODE)" == "copy" ] ; then \
		echo "info: copying global data..." ; \
		rm -rf $(CORPUS_FOLDER) ;  \
		mkdir -p $(CORPUS_FOLDER) ;  \
		cp -r $(GLOBAL_CORPUS_FOLDER)/data/* $(CORPUS_FOLDER)/ ; \
		for file in $(CORPUS_VERSION)/riksdagen-records/* ; do \
			echo "info:    copied: $${file}" ; \
		done ; \
	elif [ "$(PARLACLARIN_MODE)" == "protocols" ] ; then \
		../../bin/cp-protocols --config-filename $(CONFIG_FILENAME) --protocols ./protocols.txt ; \
	elif [ "$(PARLACLARIN_MODE)" == "subset" ] ; then \
		$(PYRIKSPROT_RUN) subset-corpus $(CONFIG_FILENAME) ./protocols.txt . --skip-download ; \
	elif [ "$(PARLACLARIN_MODE)" == "skip" ] ; then \
		echo "info: skipping protocols update..." ; \
	else \
		echo "error: unknown PARLACLARIN_MODE $(PARLACLARIN_MODE) " ; \
		exit 64 ; \
	fi

####################################################################################################
# Generate metadata database
####################################################################################################

.PHONY: metadata
metadata: reset-metadata-folder $(CONFIG_FILENAME)
	@echo "info: generating metadata..."
	@echo "info:    script: pyriksprot.scripts.riksprot2metadata:main"
	@echo "info:    corpus: $(CORPUS_FOLDER)"
	@echo "info:    source: metadata/$(METADATA_VERSION)"
	@echo "info:    target: $(METADATA_FILENAME)"
	@echo "info:      mode: $(METADATA_MODE)"
	@echo "info:    config: $(CONFIG_FILENAME)"
	@if [ "$(PARLACLARIN_MODE)" == "subset" ] ; then \
	    echo "info: skipping metadata (created in subset-corpus call)..." ; \
	elif [ "$(METADATA_MODE)" == "copy" ] ; then \
		\
		echo "info: copying global data..." ; \
		cp -r $(GLOBAL_FOLDER)/metadata/$(METADATA_VERSION) metadata/$(METADATA_VERSION) ; \
		cp -f  $(GLOBAL_FOLDER)/metadata/riksprot_metadata.$(METADATA_VERSION).db $(METADATA_FILENAME) ; \
		\
	elif [ "$(METADATA_MODE)" == "create" ] ; then \
		\
		echo "info: generating $(METADATA_FILENAME) using source metadata/$(METADATA_VERSION)" ; \
		rm -f $(METADATA_FILENAME) ; \
		$(PYRIKSPROT_RUN) metadata2db database  \
			--target-filename=$(METADATA_FILENAME) \
			$(METADATA_OPTIONS) \
			--source-folder=metadata/$(METADATA_VERSION) \
			$(CONFIG_FILENAME) ; \
		\
	elif [ "$(METADATA_MODE)" == "skip" ] ; then \
	    echo "info: skipping metadata..." ; \
	fi


####################################################################################################
# Refresh metadata database
####################################################################################################
# 		--skip-download-metadata \

metadata-refresh:
	@echo "info: creating new metadata db using existing data (no download, no index update)"
	@$(PYRIKSPROT_RUN) metadata2db database \
		--target-filename=$(METADATA_FILENAME) \
		--skip-create-index \
		--source-folder=metadata/$(METADATA_VERSION) \
		$(CONFIG_FILENAME) 

####################################################################################################
# Generate speech index
####################################################################################################

.PHONY: speech-index
speech-index:
	@echo "info: creating default speech index..."
	@echo "info:    script: pyriksprot.scripts.riksprot2speech_index:main"
	@echo "info:    source: $(CORPUS_VERSION)/tagged_frames"
	@echo "info:    target: $(CORPUS_VERSION)/speech-index.csv.gz (and .feather)"
	@$(PYRIKSPROT_RUN) speech-index $(CORPUS_VERSION)/tagged_frames \
		$(CORPUS_VERSION)/speech-index.csv.gz \
		$(METADATA_FILENAME) \
		--multiproc-processes 4

###################################################################################################
# Generate word frequencies
###################################################################################################

word-frequencies:
	@echo "info: generating word frequencies..."
	@echo "info:    script: pyriksprot.scripts.riksprot2tfs:main"
	@echo "info:    source: $(CORPUS_VERSION)/riksdagen-records"
	@echo "info:    target: $(CORPUS_VERSION)/dehyphen/word-frequencies.pkl"
	@echo "info:      mode: $(WORD_FREQUENCY_MODE)"
	@mkdir -p $(CORPUS_VERSION)/dehyphen
	@if [ "$(WORD_FREQUENCY_MODE)" == "copy" ] ; then \
		cp -r $(GLOBAL_FOLDER)/$(CORPUS_VERSION)/dehyphen/word-frequencies.pkl $(CORPUS_VERSION)/dehyphen/word-frequencies.pkl ; \
	elif [ "$(WORD_FREQUENCY_MODE)" == "create" ] ; then \
		echo "skipping: subset-corpus $(CONFIG_FILENAME) ./protocols.txt . --skip-download" ; \
		$(PYRIKSPROT_RUN) riksprot2tfs $(CORPUS_VERSION)/riksdagen-records $(CORPUS_VERSION)/dehyphen/word-frequencies.pkl ; \
	elif [ "$(WORD_FREQUENCY_MODE)" == "skip" ] ; then \
		echo "info: skipping word frequency generation " ; \
	else \
		echo "error: unknown WORD_FREQUENCY_MODE $(WORD_FREQUENCY_MODE) " ; \
		exit 64 ; \
	fi

###################################################################################################
# Generate tagged frames (VRT) corpus
###################################################################################################

tag-protocols:
	@echo "info: generating tagged frames (VRT) corpus..."
	@echo "info:    script: pyriksprot_tagger.scripts.tag:main"
	@echo "info:    config: $(CONFIG_FILENAME)"
	@echo "info:    source: $(CORPUS_VERSION)/riksdagen-records"
	@echo "info:    target: $(CORPUS_VERSION)/tagged_frames"
	@echo "info:      mode: $(TAGGING_MODE)"
	@if [ "$(TAGGING_MODE)" == "skip" ] ; then \
		echo "info: skipping tagging" ; \
	 elif [ "$(TAGGING_MODE)" == "copy" ] ; then \
		rm -rf $(CORPUS_VERSION)/tagged_frames ; \
		cp -r $(GLOBAL_FOLDER)/$(CORPUS_VERSION)/tagged_frames $(CORPUS_VERSION)/tagged_frames ; \
	 elif [ "$(TAGGING_MODE)" == "protocols" ] ; then \
		../../bin/cp-protocols --config-filename $(CONFIG_FILENAME) --protocols ./protocols.txt --type vrt --source-folder /data/swedeb/$(CORPUS_VERSION)/tagged_frames ; \
	 elif [ "$(TAGGING_MODE)" == "subset" ] ; then \
		$(PYRIKSPROT_RUN) subset-vrt-corpus $(GLOBAL_FOLDER)/$(CORPUS_VERSION)/tagged_frames \
			$(CORPUS_VERSION)/riksdagen-records $(CORPUS_VERSION)/tagged_frames ; \
	 elif [ "$(TAGGING_MODE)" == "tag" ] ; then \
		rm -rf $(CORPUS_VERSION)/tagged_frames ; \
		$(PYRIKSPROT_TAGGER_RUN) pos_tag --skip-version-check $(CONFIG_FILENAME) $(CORPUS_VERSION)/riksdagen-records $(CORPUS_VERSION)/tagged_frames ; \
	 else \
		echo "error: unknown tagging mode $(TAGGING_MODE) " ; \
		exit 64 ; \
	 fi


###################################################################################################
# Generate tagged speech corpus
###################################################################################################
BUILD_TYPE=sequential

ifeq ($(BUILD_TYPE), sequential)

tagged-speech-corpora: ./opts/tagged-speeches/*.yml
	@echo "info: generating tagged speeches corpora..."
	@echo "info:    script: pyriksprot.scripts.riksprot2speech:main"
	@echo "info:    source: $(CORPUS_VERSION)/riksdagen-records"
	@echo "skipped: rm -rf $(CORPUS_VERSION)/speeches"
	@mkdir -p $(CORPUS_VERSION)/speeches
	@for file in $^ ; do \
		echo "info:     target: $(CORPUS_VERSION)/speeches/$$(basename $${file%.yml})" ; \
		echo "info:    options: $${file}" ; \
		$(PYRIKSPROT_RUN) riksprot2speech \
			--options-filename $${file} --force \
			$(CORPUS_VERSION)/tagged_frames \
				metadata/riksprot_metadata.${METADATA_VERSION}.db \
					$(CORPUS_VERSION)/speeches/$$(basename $${file%.yml}) ; \
	done

else

YAML_CONFIGS := $(wildcard ./opts/tagged-speeches/*.yml)
TARGET_SPEECH_DIRS := $(patsubst ./opts/tagged-speeches/%.yml,$(CORPUS_VERSION)/speeches/%,$(YAML_CONFIGS))
SPEECHES_BASE_DIR := $(CORPUS_VERSION)/speeches

.PHONY: tagged-speech-corpora clean-speeches setup-speeches-dir

tagged-speech-corpora: setup-speeches-dir $(TARGET_SPEECH_DIRS)
	@echo "info: generating tagged speeches corpora..."
	@echo "info:    script: pyriksprot.scripts.riksprot2speech:main"
	@echo "info:    source: $(CORPUS_VERSION)/riksdagen-records"
	@echo "info: all tagged speech corpora successfully generated in $(SPEECHES_BASE_DIR)."

setup-speeches-dir:
	@echo "info: preparing base directory for speeches: $(SPEECHES_BASE_DIR)"
	@rm -rf $(SPEECHES_BASE_DIR)
	@mkdir -p $(SPEECHES_BASE_DIR)

$(SPEECHES_BASE_DIR)/%: ./opts/tagged-speeches/%.yml | setup-speeches-dir
	@echo "info:   generating corpus for $@"
	@echo "info:      options: $<"
	@mkdir -p $@
	@$(PYRIKSPROT_RUN) riksprot2speech \
		--options-filename $< --force \
		$(CORPUS_VERSION)/tagged_frames \
		metadata/riksprot_metadata.${METADATA_VERSION}.db \
		$@  # This is the output directory for this specific corpus

clean-speeches:
	@echo "info: cleaning $(SPEECHES_BASE_DIR)..."
	@rm -rf $(SPEECHES_BASE_DIR)

endif

###########
# ALT USING STAMPS
###########
# YAML_CONFIGS := $(wildcard ./opts/tagged-speeches/*.yml)
# SPEECHES_BASE_DIR := $(CORPUS_VERSION)/speeches
# STAMP_FILES := $(patsubst ./opts/tagged-speeches/%.yml,$(SPEECHES_BASE_DIR)/%/.stamp,$(YAML_CONFIGS))

# .PHONY: tagged-speech-corpora clean-speeches

# tagged-speech-corpora: $(STAMP_FILES)
# 	@echo "info: generating tagged speeches corpora..."
# 	@echo "info:    script: pyriksprot.scripts.riksprot2speech:main"
# 	@echo "info: all tagged speech corpora successfully generated in $(SPEECHES_BASE_DIR)."

# # Only create base dir if missing (no rm)
# $(SPEECHES_BASE_DIR):
# 	@mkdir -p $@

# # Build one corpus from one YAML config
# $(SPEECHES_BASE_DIR)/%/.stamp: ./opts/tagged-speeches/%.yml metadata/riksprot_metadata.${METADATA_VERSION}.db | $(SPEECHES_BASE_DIR)
# 	@echo "info:   generating corpus for $(SPEECHES_BASE_DIR)/$*"
# 	@echo "info:      options: $<"
# 	@mkdir -p $(SPEECHES_BASE_DIR)/$*
# 	@$(PYRIKSPROT_RUN) riksprot2speech \
# 		--options-filename $< --force \
# 		$(CORPUS_VERSION)/tagged_frames \
# 		metadata/riksprot_metadata.${METADATA_VERSION}.db \
# 		$(SPEECHES_BASE_DIR)/$*
# 	@touch $@

# clean-speeches:
# 	@echo "info: cleaning speeches directory: $(SPEECHES_BASE_DIR)"
# 	@rm -rf $(SPEECHES_BASE_DIR)

###################################################################################################
# Generate text speech corpora
###################################################################################################

text-corpora: ./opts/plain-text-speeches/*.yml
	@echo "info: generating text speech corpora..."
	@echo "info:    script: pyriksprot.scripts.riksprot2speech_text:main"
	@echo "info:    source: $(CORPUS_VERSION)/riksdagen-records"
	@mkdir -p $(CORPUS_VERSION)/speeches
	@for file in $^ ; do \
		echo "info:    target: $(CORPUS_VERSION)/speeches/$$(basename $${file%.yml})" ; \
		echo "info:   options: $${file}" ; \
		$(PYRIKSPROT_RUN) riksprot2speech_text \
			--options-filename $${file} --force \
			$(CORPUS_VERSION)/riksdagen-records \
				metadata/riksprot_metadata.${METADATA_VERSION}.db \
					$(CORPUS_VERSION)/speeches/$$(basename $${file%.yml}).zip ; \
	done

###################################################################################################
# Generate DTM corpora
###################################################################################################

check-vectorize-id:
	@command -v vectorize-id >/dev/null 2>&1 || { \
		echo "error: DTM corpora needs `vectorize-id` which is not available"; \
		echo "info: install humlab-penelope[full] in the current environment" or activate existing environment; \
		echo "info: see https://github.com/humlab/penelope" ; \
		echo "info: python -m venv .venv && . .venv/bin/activate && pip install humlab-penelope[full]" ; \
		exit 1; \
	}

dtm-corpora: ./opts/dtm/*.yml
	@echo "info: generating DTM corpora..."
	@echo "note: humlab-penelope (vectorize-id) must be installed in current environment"
	@echo "info:    script: penelope.vectorize-id"
	@mkdir -p $(CORPUS_VERSION)/dtm
	@for file in $^ ; do \
	 	tag=$$(basename $${file%.yml}) ; \
		echo "info:    source: $(CORPUS_VERSION)/speeches/tagged_frames_speeches_$${tag}.feather" \
		echo "info:    target: $(CORPUS_VERSION)/dtm/$${tag}" ; \
		echo "info:   options: $${file}" ; \
		rm -rf $(CORPUS_VERSION)/dtm/$${tag} ; \
		$(PENELOPE_RUN) vectorize-id \
		    --create-subfolder \
			--options-filename $${file} \
			--corpus-source $(CORPUS_VERSION)/speeches/tagged_frames_speeches_$${tag}.feather \
			--output-folder $(CORPUS_VERSION)/dtm \
			--output-tag $${tag} ; \
	done

###################################################################################################
# Generate bootstrap speech corpus (read by the Swedeb API from /data/speeches/bootstrap_corpus)
###################################################################################################

.PHONY: bootstrap-corpus
bootstrap-corpus:
	@echo "info: generating bootstrap speech corpus..."
	@echo "info:    script: api_swedeb.workflows.scripts.build_speech_corpus_cli"
	@echo "info:    source: $(CORPUS_VERSION)/tagged_frames"
	@echo "info:    target: $(CORPUS_VERSION)/speeches/bootstrap_corpus"
	@echo "info:  metadata: $(METADATA_FILENAME)"
	@test -d $(CORPUS_VERSION)/tagged_frames || { echo "error: $(CORPUS_VERSION)/tagged_frames not found" >&2; exit 1; }
	@test -f $(METADATA_FILENAME) || { echo "error: $(METADATA_FILENAME) not found" >&2; exit 1; }
	@mkdir -p $(CORPUS_VERSION)/speeches
	@rm -rf $(CORPUS_VERSION)/speeches/bootstrap_corpus
	@$(SWEDEB_API_RUN) python -m api_swedeb.workflows.scripts.build_speech_corpus_cli \
		--tagged-frames $(CORPUS_VERSION)/tagged_frames \
		--output-root $(CORPUS_VERSION)/speeches/bootstrap_corpus \
		--corpus-version $(CORPUS_VERSION) \
		--metadata-version $(METADATA_VERSION) \
		--metadata-db $(METADATA_FILENAME) \
		--num-processes $(BOOTSTRAP_CORPUS_PROCESSES)

###################################################################################################
# Copy the metadata database into the corpus folder
# The API container mounts only the corpus folder as /data, and metadata.filename
# (e.g. /data/riksprot_metadata.v1.3.0.db) must resolve inside it.
###################################################################################################

.PHONY: copy-metadata-db
copy-metadata-db:
	@echo "info: copying metadata database into the corpus folder..."
	@echo "info:    source: $(METADATA_FILENAME)"
	@echo "info:    target: $(CORPUS_VERSION)/riksprot_metadata.$(METADATA_VERSION).db"
	@test -f $(METADATA_FILENAME) || { echo "error: $(METADATA_FILENAME) not found" >&2; exit 1; }
	@mkdir -p $(CORPUS_VERSION)
	@cp -p $(METADATA_FILENAME) $(CORPUS_VERSION)/riksprot_metadata.$(METADATA_VERSION).db

###################################################################################################
# Generate VRT corpora
###################################################################################################

check-riksprot2vrt:
	@command -v $(PYRIKSPROT_RUN) riksprot2vrt >/dev/null 2>&1 || { \
		echo "error: command riksprot2vrt is not available"; \
		echo "info: install pyriksprot in the current environment or activate existing environment"; \
		echo "info: python -m venv .venv && . .venv/bin/activate && pip install pyriksprot" ; \
		exit 1; \
	}

.PHONY: vrt-data
vrt-data: check-riksprot2vrt
	@echo "info: generating CWB extended VRT corpora..."
	@echo "info:    script: riksprot2vrt"
	@echo "info:    source: $(CORPUS_VERSION)/tagged_frames"
	@echo "info:    target: $(CORPUS_VERSION)/vrt"
	@rm -rf $(CORPUS_VERSION)/vrt && mkdir -p $(CORPUS_VERSION)/vrt
	@$(PYRIKSPROT_RUN) riksprot2vrt \
		--source-folder $(CORPUS_VERSION)/tagged_frames \
		--target-folder $(CORPUS_VERSION)/vrt \
		--metadata-filename metadata/riksprot_metadata.${METADATA_VERSION}.db \
		--merge-strategy chain \
		--structural-tag protocol \
		--structural-tag speech \
		--batch-tag year

cwb-make-exists = $(if $(shell which cwb-make 2> /dev/null),true,false)

.PHONY: cwb-info
cwb-info:
	@echo "      Project: $(PROJECT_NAME)"
	@echo "     Registry: $(CWB_REGISTRY_FOLDER)"
	@echo "   Entry name: $(CWB_REGISTRY_ENTRY)"
	@echo "  Corpus name: $(CWB_CORPUS_NAME)"
	@echo "Target folder: $(CWB_TARGET_FOLDER)"
	@cwb-describe-corpus  -r $(CWB_REGISTRY_FOLDER) $(CWB_CORPUS_NAME)

#####################################################################################################
# Generate CWB corpora
#####################################################################################################

.PHONY: cwb-data
cwb-data:
	@echo "info: generating CWB extended VRT corpora..."
	@echo "     script: cwb-encode"
	@echo "     source: $(CORPUS_VERSION)/vrt"
	@echo "     target: $(CORPUS_VERSION)/cwb"
	@echo "   registry: $(CWB_REGISTRY_FOLDER)"
	@echo "  CWB entry: $(CWB_REGISTRY_ENTRY)"
	@rm -rf $(CWB_TARGET_FOLDER) && mkdir -p $(CWB_TARGET_FOLDER)
	@if [ ! -d "$(CWB_REGISTRY_FOLDER)" ] ; then \
		mkdir -p $(CWB_REGISTRY_FOLDER) ; \
	fi
	@echo "info: encoding corpus with cwb-encode..."
	@echo "note: xpos is excluded from indexing to reduce index size (can be re-enabled adding -P xpos)"
	@cwb-encode -d $(CWB_TARGET_FOLDER) -sxBC9 -c utf8 \
		-F `pwd`/$(CORPUS_VERSION)/vrt \
		-R $(CWB_REGISTRY_FOLDER)/$(CWB_REGISTRY_ENTRY) \
		-P lemma -P pos \
		-S year:0+year+title \
		-S protocol:0+title+date+chamber \
		-S speech:0+id+title+who+date+party_id+gender_id+office_type_id+sub_office_type_id+name+page_number
	@if [ "$(cwb-make-exists)" == "true" ]; then \
		cwb-make -r $(CWB_REGISTRY_FOLDER) -V $(CWB_CORPUS_NAME); \
	else \
		echo "info: cwb-make not found, skipping corpus creation"; \
		echo "info: run 'sudo cpan install CWB' to install the CWB/Perl toolkit" ; \
	fi

	@cwb-describe-corpus -r $(CWB_REGISTRY_FOLDER) $(CWB_CORPUS_NAME)
	@cp ../resources/riksprot_corpus $(CWB_REGISTRY_FOLDER)/riksprot_corpus
	@echo "info: CWB corpus $(CWB_CORPUS_NAME) created in $(CWB_TARGET_FOLDER)"
	@echo "info: Stored registry entry $(CWB_REGISTRY_ENTRY) in $(CWB_REGISTRY_FOLDER)"

describe-corpus:
	@echo "info: describing CWB corpus $(CWB_CORPUS_NAME)"
	@cwb-describe-corpus -r $(CWB_REGISTRY_FOLDER) $(CWB_CORPUS_NAME)

generic-cwb-registry-entry:
	@sed -E -e "s/^(ID[[:space:]]*)$(CWB_REGISTRY_ENTRY)$$/\\1riksprot_corpus/"  \
			-e "s/$(CWB_REGISTRY_ENTRY)/RIKSPROT_CORPUS/I"  \
			-e "s/^(HOME[[:space:]]*).*$$/\\1\/data\/cwb/" \
			-e "s/^(INFO[[:space:]]*).*$$/\\1\/data\/cwb\/.info/" \
				$(CWB_REGISTRY_FOLDER)/$(CWB_REGISTRY_ENTRY) > $(CWB_REGISTRY_FOLDER)/riksprot_corpus


cwb-data-manual-compress:
	@echo "info: compressing CWB $(CWB_CORPUS_NAME) manually"
	@cwb-makeall -r $(CWB_REGISTRY_FOLDER) -V $(CWB_CORPUS_NAME);
	@echo rm $(cwb-huffcode -A $(CWB_CORPUS_NAME) | grep "You can delete" | cut -d '<' -f2 | cut -d '>' -f1)
	@echo rm $(cwb-compress-rdx -A $(CWB_CORPUS_NAME) | grep "You can delete" | cut -d '<' -f2 | cut -d '>' -f1)


# FIXME: VERSION CHECKS
# METADATA_GIT_FOLDER=$(shell yq '.metadata.github.local_folder' $(CONFIG_FILENAME))
# CORPUS_FOLDER=$(shell yq '.corpus.folder' $(CONFIG_FILENAME))

# ifeq ($(wildcard $(CORPUS_FOLDER)/.git),)
# CHECKED_OUT_TAG := $(CORPUS_VERSION)
# else
# CHECKED_OUT_TAG=$(shell git -C $(CORPUS_FOLDER) describe --tags)
# endif

# ifeq ($(wildcard $(METADATA_GIT_FOLDER)/.git),)
# CHECKED_OUT_METADATA_TAG := $(METADATA_VERSION)
# else
# CHECKED_OUT_METADATA_TAG=$(shell git -C $(METADATA_GIT_FOLDER) describe --tags)
# endif

# ifneq ($(CORPUS_VERSION),$(CHECKED_OUT_TAG))
# 	$(error repository tag $(CHECKED_OUT_TAG) and .env tag $(CORPUS_VERSION) mismatch)
# endif
# ifneq ($(METADATA_VERSION),$(CHECKED_OUT_METADATA_TAG))
# 	$(error repository tag $(CHECKED_OUT_TAG) and .env tag $(METADATA_VERSION) mismatch)
# endif

# MOVED FROM PYRIKSPROT/Makefile
# verify-metadata-filenames:
# 	@echo "info: checking metadata filenames for $(METADATA_VERSION)"
# 	@PYTHONPATH=. poetry run python pyriksprot/scripts/metadata2db.py filenames $(CONFIG_FILENAME) $(METADATA_VERSION)

# verify-metadata-columns:
# 	@PYTHONPATH=. poetry run python pyriksprot/scripts/metadata2db.py columns $(CONFIG_FILENAME) $(METADATA_VERSION)

.PHONY: metadata-database-vacuum
metadata-database-vacuum:
	@sqlite3 $(METADATA_FILENAME) "VACUUM;"

# LIGHT_METADATA_DB_NAME=riksprot_metadata.$(METADATA_VERSION).light.db

# .PHONY: metadata-light-database
# metadata-light-database:
# 	@cp -f metadata/$(METADATA_DATABASE_NAME) metadata/$(LIGHT_METADATA_DB_NAME)
# 	@sqlite3 metadata/$(LIGHT_METADATA_DB_NAME) < ./metadata/10_make_light.sql
# 	@sqlite3 metadata/$(LIGHT_METADATA_DB_NAME) "VACUUM;"
# 	@cp -f metadata/$(LIGHT_METADATA_DB_NAME) $(shell yq '.root_folder' $(CONFIG_FILENAME))/metadata

# TEST_METADATA=tests/test_data/source/$(CORPUS_VERSION)/riksprot_metadata.db

.PHONY: metadata-dump-schema
metadata-dump-schema:
	@echo -e ".output riksprot_metadata_testdata_$(METADATA_VERSION).sql\n.dump\n.exit" | sqlite3 $(METADATA_FILENAME)
	@echo -e ".output riksprot_metadata_testdata_schema_$(METADATA_VERSION).sql\n.schema\n.exit" | sqlite3 $(METADATA_FILENAME)
