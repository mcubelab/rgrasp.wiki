To search and replace a word within a git repo, use:

` git grep -lz '<word_to_search>' | xargs -0 perl -i'' -pE "s/<word_to_search>/<word_to_replace>/g"`

Example:

` git grep -lz 'RGRASP_BASE' | xargs -0 perl -i'' -pE "s/RGRASP_BASE/CODE_BASE/g"`