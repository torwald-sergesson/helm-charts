CHART_DIR := .

.PHONY: lint template test

lint:
	helm dependency update $(CHART_DIR)
	helm lint -f $(CHART_DIR)/ci/test-values.yaml $(CHART_DIR)

template:
	helm dependency update $(CHART_DIR)
	helm template disco $(CHART_DIR) -f $(CHART_DIR)/ci/test-values.yaml

test:
	helm dependency update $(CHART_DIR)
	helm unittest $(CHART_DIR)
