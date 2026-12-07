# Add Vale to the lint and ci targets.
.PHONY: lint
lint:: vale

.PHONY: ci
ci:: vale

################################################################################

# vale --- Check the style of prose using Vale, as configured in .vale.ini.
#
# Vale is given every file that Git does not ignore, including untracked files.
# It applies rules only to the files that match a section of .vale.ini, such as
# [*.md], and it skips binary files.
#
# --no-global stops Vale from reading any global configuration, which may differ
# between machines. --no-wrap prints each alert on one line, whatever the width
# of the terminal.
.PHONY: vale
vale: artifacts/vale.touch $(MF_TOOL_REQ)
	git-find . -type f -exec tool-exec vale --no-global --no-wrap {} +

################################################################################

# artifacts/vale.touch records that "vale sync" has run. "vale sync" downloads
# the packages listed in .vale.ini to the directory named by its StylesPath
# setting. It runs again when .vale.ini changes, or after "make clean".
artifacts/vale.touch: .vale.ini $(MF_TOOL_REQ)
	@mkdir -p "$(@D)"
	tool-exec vale --no-global sync
	@touch "$@"
