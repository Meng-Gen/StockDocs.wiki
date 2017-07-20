# Task:

## General Design:

* Target: manager, stock symbol, balance sheet...

* State: initial, final...

* Date Interval: daily, quarterly, yearly

* Parameters: stock symbol...

## Life Cycle: 

Initial → Phase 1 → Phase 2 → Final

## Phase 1: Stock Symbol Scheduler

### Life Cycle:
Initial → Task Creating → Task Resuming → Ready → Crawling → Crawled → Ingesting → Ingested → Final

* Task Creating: 
    * Create new tasks in the specific day
    * The status of task should be ready
    * Do not create duplicated tasks 

* Task Resuming: 
    * Check the state in the database
    * Move to the safe state for each task (For example, we should change the current state to ready if the previous state is crawling)
    * The safe state is one of the following states: ready, crawled, ingested and final

* Ready:
    * Move to the next state: crawling

* Crawling:
    * Crawl stock symbol from web content
    * Move to the next state: crawled

* Crawled:
    * Move to the next state: ingesting

* Ingesting:
    * Assemble friendly data from web content
    * Ingest data into the database
    * Move to the next state: ingested

* Ingested:
    * Move to the next state: final

* Final:
    * Do nothing

## Phase 2: Financial Statement Scheduler

* balance sheet
* capital increase history
* ...

### Life Cycle (Same as Phase 1)
Initial → Task Creating → Task Resuming → Ready → Crawling → Crawled → Ingesting → Ingested → Final
