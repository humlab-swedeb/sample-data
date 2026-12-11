include .env
include ../Makefile

SHELL := /bin/bash

ifndef CORPUS_VERSION
$(error environment variable CORPUS_VERSION is undefined)
endif

DATA_FOLDER=.
PARLACLARIN_MODE=copy
METADATA_MODE=create
# METADATA_OPTIONS=--skip-download-metadata
METADATA_OPTIONS=
TAGGING_MODE=tag
WORD_FREQUENCY_MODE=create
CWB_REGISTRY_FOLDER=$(shell pwd)/$(CORPUS_VERSION)/registry

