cat("--- ~/.Rprofile ---\n")
# if (file.exists("~/.Rprofile"))
#   source("~/.Rprofile")

if (require("data.table")) {
  .nth = min(data.table::getDTthreads(), 8)
  data.table::setDTthreads(.nth)
}

if (require("cham")) {
  db = cham::duckdb_conn$new(config = list(threads = .nth))
}

options(
  scipen=20,
  pillar.max_dec_width=20,
  dplyr.width = Inf
)
cat(format(Sys.time(), usetz=T), "\n")
cat("---\n")
