cat("--- ~/.Rprofile ---\n")
# if (file.exists("~/.Rprofile"))
#   source("~/.Rprofile")

if (suppressPackageStartupMessages(require("data.table", warn.conflicts = F))) {
  .nth = min(data.table::getDTthreads(), 8)
  data.table::setDTthreads(.nth)
  cat("Chargement du package data.table\n")
}

if (suppressPackageStartupMessages(require("cham"))) {
  db = cham::duckdb_conn$new(config = list(threads = .nth))
  cat("Chargement du package cham\n")
}

options(
  scipen=20,
  pillar.max_dec_width=20,
  dplyr.width = Inf
)
cat(format(Sys.time(), usetz=T), "\n")
cat("---\n")
