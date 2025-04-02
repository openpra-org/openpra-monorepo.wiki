{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "id": "core",
  "title": "core",
  "definitions": {
    "Component": {
      "description": "Base interface for components",
      "properties": {
        "description": {
          "description": "Description of the component",
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "systemId": {
          "description": "System this component belongs to",
          "type": "string"
        },
        "type": {
          "description": "Type of component",
          "type": "string"
        },
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        }
      },
      "required": [
        "name",
        "systemId",
        "type",
        "uuid"
      ],
      "type": "object"
    },
    "ComponentReference": {
      "type": "string",
      "pattern": "^CMP-[A-Za-z0-9_-]+$",
      "description": "String matching pattern: ^CMP-[A-Za-z0-9_-]+$"
    },
    "ComponentRegistry": {
      "description": "Interface representing a component registry",
      "properties": {
        "components": {
          "$ref": "#/definitions/Record<ComponentReference,Component>",
          "description": "Map of component IDs to components"
        },
        "description": {
          "description": "Description of this registry",
          "type": "string"
        },
        "lastUpdated": {
          "description": "Last updated timestamp",
          "type": "string"
        },
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        },
        "version": {
          "description": "Version of this registry",
          "type": "string"
        }
      },
      "required": [
        "components",
        "lastUpdated",
        "uuid",
        "version"
      ],
      "type": "object"
    },
    "ComponentType": {
      "description": "Interface for component types",
      "properties": {
        "category": {
          "description": "Category of the component type",
          "type": "string"
        },
        "commonCharacteristics": {
          "$ref": "#/definitions/Record<string,any>",
          "description": "Common characteristics of this component type"
        },
        "description": {
          "description": "Description of the component type",
          "type": "string"
        },
        "lastUpdated": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        },
        "version": {
          "type": "string"
        }
      },
      "required": [
        "category",
        "commonCharacteristics",
        "lastUpdated",
        "name",
        "uuid",
        "version"
      ],
      "type": "object"
    },
    "ComponentTypeReference": {
      "type": "string",
      "pattern": "^CMPTYPE-[A-Za-z0-9_-]+$",
      "description": "String matching pattern: ^CMPTYPE-[A-Za-z0-9_-]+$"
    },
    "Record<ComponentReference,Component>": {
      "type": "object",
      "additionalProperties": {
        "type": "object",
        "description": "Value of type Component associated with the key"
      }
    },
    "Record<string,any>": {
      "type": "object",
      "additionalProperties": {
        "type": "object",
        "description": "Value of type any associated with the key"
      }
    },
    "BaseAssumption": {
      "description": "Base interface for assumptions across technical elements.\nProvides a consistent structure for documenting assumptions.",
      "properties": {
        "addressingPlans": {
          "description": "Plans to address or validate the assumption",
          "type": "string"
        },
        "description": {
          "description": "Description of the assumption",
          "type": "string"
        },
        "impact": {
          "description": "Impact of the assumption on the analysis",
          "type": "string"
        },
        "isPreOperational": {
          "description": "Whether this is a pre-operational assumption (due to lack of as-built/as-operated details)",
          "type": "boolean"
        },
        "limitations": {
          "description": "Limitations imposed by this assumption",
          "items": {
            "type": "string"
          },
          "type": "array"
        },
        "rationale": {
          "description": "Justification or rationale for the assumption",
          "type": "string"
        },
        "references": {
          "description": "References to supporting documentation",
          "items": {
            "type": "string"
          },
          "type": "array"
        },
        "status": {
          "description": "Current status of the assumption",
          "enum": [
            "CLOSED",
            "IN_PROGRESS",
            "OPEN"
          ],
          "type": "string"
        },
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        }
      },
      "required": [
        "description",
        "uuid"
      ],
      "type": "object"
    },
    "BaseDesignInformation": {
      "description": "Base interface for design information sources and their traceability\n\nThis interface provides a structured way to reference design documents that inform \ntechnical element development, particularly important for:\n- Success criteria bases\n- Deterministic analyses\n- Technical basis for barrier treatment\n- Pre-operational PRA assumptions and their resolution",
      "properties": {
        "date": {
          "description": "Date of the source document",
          "format": "date",
          "type": "string"
        },
        "description": {
          "description": "Description of the design information",
          "type": "string"
        },
        "requirementId": {
          "description": "Requirement identifier for traceability",
          "type": "string"
        },
        "revision": {
          "description": "Document revision identifier",
          "type": "string"
        },
        "sourceId": {
          "description": "Identifier for the design source document",
          "type": "string"
        },
        "sourceType": {
          "description": "Type of source document (e.g., \"drawing\", \"calculation\", \"specification\")",
          "type": "string"
        },
        "standardSection": {
          "description": "Section number in relevant standard (e.g., NRC RG 1.247)",
          "type": "string"
        }
      },
      "required": [
        "sourceId",
        "sourceType"
      ],
      "type": "object"
    },
    "BaseModelUncertaintyDocumentation": {
      "description": "Base interface for model uncertainty documentation across technical elements.\nProvides a consistent structure for documenting uncertainties and assumptions.",
      "properties": {
        "description": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "reasonableAlternatives": {
          "description": "Reasonable alternatives considered",
          "items": {
            "properties": {
              "alternative": {
                "description": "Alternative description",
                "type": "string"
              },
              "applicableElements": {
                "description": "Applicable elements",
                "items": {
                  "type": "string"
                },
                "type": "array"
              },
              "reasonNotSelected": {
                "description": "Reason not selected",
                "type": "string"
              }
            },
            "required": [
              "alternative",
              "reasonNotSelected"
            ],
            "type": "object"
          },
          "type": "array"
        },
        "relatedAssumptions": {
          "description": "Related assumptions",
          "items": {
            "properties": {
              "applicableElements": {
                "description": "Applicable elements",
                "items": {
                  "type": "string"
                },
                "type": "array"
              },
              "assumption": {
                "description": "Assumption description",
                "type": "string"
              },
              "basis": {
                "description": "Basis for assumption",
                "type": "string"
              }
            },
            "required": [
              "assumption",
              "basis"
            ],
            "type": "object"
          },
          "type": "array"
        },
        "requirementReference": {
          "description": "Reference to requirement",
          "type": "string"
        },
        "uncertaintySources": {
          "description": "Sources of model uncertainty",
          "items": {
            "properties": {
              "applicableElements": {
                "description": "Applicable elements",
                "items": {
                  "type": "string"
                },
                "type": "array"
              },
              "impact": {
                "description": "Impact on analysis",
                "type": "string"
              },
              "source": {
                "description": "Source description",
                "type": "string"
              }
            },
            "required": [
              "impact",
              "source"
            ],
            "type": "object"
          },
          "type": "array"
        },
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        }
      },
      "required": [
        "name",
        "reasonableAlternatives",
        "relatedAssumptions",
        "uncertaintySources",
        "uuid"
      ],
      "type": "object"
    },
    "BasePeerReviewDocumentation": {
      "description": "Base interface for peer review documentation across technical elements.\nProvides a consistent structure for documenting peer reviews.",
      "properties": {
        "description": {
          "type": "string"
        },
        "findingsAndObservations": {
          "description": "Findings and observations",
          "items": {
            "properties": {
              "associatedRequirements": {
                "description": "Associated requirements",
                "items": {
                  "type": "string"
                },
                "type": "array"
              },
              "description": {
                "description": "Description of the finding",
                "type": "string"
              },
              "id": {
                "description": "Finding ID",
                "type": "string"
              },
              "resolutionActions": {
                "description": "Resolution actions",
                "items": {
                  "type": "string"
                },
                "type": "array"
              },
              "resolutionStatus": {
                "description": "Resolution status",
                "enum": [
                  "CLOSED",
                  "IN_PROGRESS",
                  "OPEN"
                ],
                "type": "string"
              },
              "significance": {
                "$ref": "#/definitions/ImportanceLevel",
                "description": "Significance of the finding"
              }
            },
            "required": [
              "description",
              "id",
              "resolutionStatus",
              "significance"
            ],
            "type": "object"
          },
          "type": "array"
        },
        "methodology": {
          "description": "Review methodology",
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "reportReference": {
          "description": "Review report reference",
          "type": "string"
        },
        "reviewDate": {
          "description": "Review date",
          "type": "string"
        },
        "reviewers": {
          "description": "Review team members",
          "items": {
            "type": "string"
          },
          "type": "array"
        },
        "scope": {
          "description": "Scope of the review",
          "type": "string"
        },
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        }
      },
      "required": [
        "findingsAndObservations",
        "methodology",
        "name",
        "reviewDate",
        "reviewers",
        "scope",
        "uuid"
      ],
      "type": "object"
    },
    "BasePreOperationalAssumptionsDocumentation": {
      "description": "Base interface for pre-operational assumptions documentation across technical elements.\nProvides a consistent structure for documenting assumptions made before operation.",
      "properties": {
        "assumptions": {
          "description": "Assumptions due to lack of as-built, as-operated details",
          "items": {
            "$ref": "#/definitions/PreOperationalAssumption"
          },
          "type": "array"
        },
        "description": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "supportingDocumentationReferences": {
          "description": "References to supporting documentation",
          "items": {
            "type": "string"
          },
          "type": "array"
        },
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        },
        "validationPhase": {
          "description": "Plant construction or operational phase when assumption can be validated",
          "type": "string"
        }
      },
      "required": [
        "assumptions",
        "name",
        "uuid"
      ],
      "type": "object"
    },
    "BaseProcessDocumentation": {
      "description": "Base interface for process documentation across technical elements.\nProvides a consistent structure for documenting analysis processes.",
      "properties": {
        "description": {
          "type": "string"
        },
        "designInformation": {
          "description": "Design information sources used in the analysis",
          "items": {
            "$ref": "#/definitions/BaseDesignInformation"
          },
          "type": "array"
        },
        "inputsDescription": {
          "description": "Description of inputs used in the analysis",
          "type": "string"
        },
        "methodsDescription": {
          "description": "Description of methods applied in the analysis",
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "processDescription": {
          "description": "Description of the overall process used",
          "type": "string"
        },
        "requirementReferences": {
          "description": "Traceability to requirements",
          "items": {
            "properties": {
              "implementation": {
                "description": "How the requirement is addressed",
                "type": "string"
              },
              "requirementId": {
                "description": "Requirement identifier",
                "type": "string"
              }
            },
            "required": [
              "implementation",
              "requirementId"
            ],
            "type": "object"
          },
          "type": "array"
        },
        "resultsDescription": {
          "description": "Description of the results of the analysis",
          "type": "string"
        },
        "supportingDocumentationReferences": {
          "description": "References to supporting documentation",
          "items": {
            "type": "string"
          },
          "type": "array"
        },
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        }
      },
      "required": [
        "name",
        "processDescription",
        "uuid"
      ],
      "type": "object"
    },
    "BaseTraceabilityDocumentation": {
      "description": "Base interface for traceability documentation across technical elements.\nProvides a consistent structure for documenting traceability of work.\n\nThis interface supports HLR-ES-D and similar requirements across technical elements\nby providing a structured way to document decisions, data sources, and changes.",
      "properties": {
        "analysisFlowDiagram": {
          "description": "Reference to a diagram showing the analysis flow",
          "type": "string"
        },
        "changeLog": {
          "description": "Log of changes to the analysis",
          "items": {
            "properties": {
              "analyst": {
                "description": "Person who made the changes",
                "type": "string"
              },
              "changes": {
                "description": "Description of changes made",
                "items": {
                  "type": "string"
                },
                "type": "array"
              },
              "date": {
                "description": "Date of change",
                "type": "string"
              },
              "version": {
                "description": "Version identifier",
                "type": "string"
              }
            },
            "required": [
              "analyst",
              "changes",
              "date",
              "version"
            ],
            "type": "object"
          },
          "type": "array"
        },
        "crossReferences": {
          "description": "Cross-references to other technical elements",
          "items": {
            "properties": {
              "description": {
                "description": "Description of the relationship",
                "type": "string"
              },
              "elementId": {
                "description": "ID of the referenced element",
                "type": "string"
              },
              "relationship": {
                "description": "Type of relationship",
                "type": "string"
              },
              "technicalElement": {
                "description": "Technical element type",
                "type": "string"
              }
            },
            "required": [
              "elementId",
              "relationship",
              "technicalElement"
            ],
            "type": "object"
          },
          "type": "array"
        },
        "dataSourceReferences": {
          "$ref": "#/definitions/Record<string,string[]>",
          "description": "References to data sources used in the analysis"
        },
        "description": {
          "type": "string"
        },
        "modelingDecisions": {
          "$ref": "#/definitions/Record<string,string>",
          "description": "Key modeling decisions and their justifications"
        },
        "name": {
          "type": "string"
        },
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        }
      },
      "required": [
        "name",
        "uuid"
      ],
      "type": "object"
    },
    "ImportanceLevel": {
      "description": "Provides consistent categorization of significance levels across the PRA technical elements",
      "enum": [
        "HIGH",
        "MEDIUM",
        "LOW"
      ],
      "type": "string"
    },
    "PreOperationalAssumption": {
      "description": "Interface for pre-operational assumptions that are made due to lack of as-built, as-operated details.\nExtends the base assumption with additional properties specific to pre-operational contexts.",
      "properties": {
        "addressingPlans": {
          "description": "Plans to address or validate the assumption",
          "type": "string"
        },
        "assumptionId": {
          "description": "Unique identifier for the assumption within its context",
          "type": "string"
        },
        "description": {
          "description": "Description of the assumption",
          "type": "string"
        },
        "impact": {
          "description": "Impact of the assumption on the analysis",
          "type": "string"
        },
        "isPreOperational": {
          "description": "Whether this is a pre-operational assumption (due to lack of as-built/as-operated details)",
          "type": "boolean"
        },
        "limitations": {
          "description": "Limitations imposed by this assumption - required for pre-operational assumptions",
          "items": {
            "type": "string"
          },
          "type": "array"
        },
        "rationale": {
          "description": "Justification or rationale for the assumption",
          "type": "string"
        },
        "references": {
          "description": "References to supporting documentation",
          "items": {
            "type": "string"
          },
          "type": "array"
        },
        "requiredDesignInformation": {
          "description": "Design information needed to resolve the assumption",
          "items": {
            "$ref": "#/definitions/BaseDesignInformation"
          },
          "type": "array"
        },
        "resolutionPlan": {
          "description": "Specific resolution plan for addressing this assumption",
          "type": "string"
        },
        "status": {
          "description": "Current status - required for pre-operational assumptions",
          "enum": [
            "CLOSED",
            "IN_PROGRESS",
            "OPEN"
          ],
          "type": "string"
        },
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        }
      },
      "required": [
        "assumptionId",
        "description",
        "limitations",
        "status",
        "uuid"
      ],
      "type": "object"
    },
    "Record<string,string>": {
      "type": "object",
      "additionalProperties": {
        "type": "string",
        "description": "String value associated with the key"
      }
    },
    "Record<string,string[]>": {
      "type": "object",
      "additionalProperties": {
        "type": "object",
        "description": "Value of type string[] associated with the key"
      }
    },
    "BaseEvent": {
      "description": "Base Event - parent of all events",
      "properties": {
        "description": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        }
      },
      "required": [
        "name",
        "uuid"
      ],
      "type": "object"
    },
    "BasicEvent": {
      "description": "Basic Event type",
      "properties": {
        "description": {
          "type": "string"
        },
        "eventType": {
          "const": "BASIC",
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        }
      },
      "required": [
        "eventType",
        "name",
        "uuid"
      ],
      "type": "object"
    },
    "Frequency": {
      "allOf": [
        {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "minimum",
                      "type": "string"
                    },
                    {
                      "const": "exclusiveMinimum",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "minimum",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "minimum": {
                      "const": 0,
                      "type": "number"
                    }
                  },
                  "required": [
                    "minimum"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "number",
                  "type": "string"
                },
                "validate": {
                  "const": "0 <= $input",
                  "type": "string"
                },
                "value": {
                  "const": 0,
                  "type": "number"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        },
        {
          "type": "number"
        }
      ],
      "description": "Used for event frequencies across different event types"
    },
    "FrequencyUnit": {
      "description": "Standardized units for expressing event frequencies across the PRA",
      "enum": [
        "per-reactor-year",
        "per-calendar-year",
        "per-critical-year",
        "per-demand",
        "per-plant-year"
      ],
      "type": "string"
    },
    "FunctionalEvent": {
      "description": "Functional Event type",
      "properties": {
        "description": {
          "type": "string"
        },
        "eventType": {
          "const": "FUNCTIONAL",
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        }
      },
      "required": [
        "eventType",
        "name",
        "uuid"
      ],
      "type": "object"
    },
    "InitiatingEvent": {
      "description": "Initiating Event type",
      "properties": {
        "description": {
          "type": "string"
        },
        "eventType": {
          "const": "INITIATING",
          "type": "string"
        },
        "frequency": {
          "$ref": "#/definitions/Frequency"
        },
        "name": {
          "type": "string"
        },
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        }
      },
      "required": [
        "eventType",
        "frequency",
        "name",
        "uuid"
      ],
      "type": "object"
    },
    "TopEvent": {
      "description": "Top Event",
      "properties": {
        "description": {
          "type": "string"
        },
        "eventSubType": {
          "const": "TOP",
          "type": "string"
        },
        "eventType": {
          "const": "FUNCTIONAL",
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        }
      },
      "required": [
        "eventSubType",
        "eventType",
        "name",
        "uuid"
      ],
      "type": "object"
    },
    "Named": {
      "properties": {
        "description": {
          "type": "string"
        },
        "name": {
          "type": "string"
        }
      },
      "required": [
        "name"
      ],
      "type": "object"
    },
    "Unique": {
      "properties": {
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        }
      },
      "required": [
        "uuid"
      ],
      "type": "object"
    },
    "Versioned": {
      "properties": {
        "lastUpdated": {
          "type": "string"
        },
        "version": {
          "type": "string"
        }
      },
      "required": [
        "lastUpdated",
        "version"
      ],
      "type": "object"
    },
    "ModelType": {
      "description": "Represents a specific PRA model type",
      "properties": {
        "color": {
          "description": "Colour code for visualization (integer representation, (used in SAPHIRE))",
          "type": "number"
        },
        "description": {
          "description": "Detailed description of the model type.",
          "type": "string"
        },
        "name": {
          "description": "Name of the model type.",
          "type": "string"
        },
        "num": {
          "description": "Numerical identifier for the model type.",
          "type": "number"
        },
        "suffix": {
          "description": "Suffix associated with this model type (used in SAPHIRE).",
          "type": "string"
        }
      },
      "required": [
        "description",
        "name",
        "num"
      ],
      "type": "object"
    },
    "Function": {
      "properties": {
        "arguments": {},
        "caller": {
          "$ref": "#/definitions/Function"
        },
        "length": {
          "type": "number"
        },
        "name": {
          "type": "string"
        },
        "prototype": {}
      },
      "required": [
        "arguments",
        "caller",
        "length",
        "name",
        "prototype"
      ],
      "type": "object"
    },
    "QuantificationDirection": {
      "description": "Enum for the direction of quantification workflow",
      "enum": [
        "SYSTEM_TO_DATA",
        "DATA_TO_SYSTEM",
        "BIDIRECTIONAL"
      ],
      "type": "string"
    },
    "QuantificationReference": {
      "description": "Interface for a quantification reference that bridges between \ndata-analysis and systems-analysis modules",
      "properties": {
        "dataAnalysisReference": {
          "description": "Reference to component or component basic event in data-analysis",
          "type": "string"
        },
        "id": {
          "description": "Unique identifier for this quantification reference",
          "type": "string"
        },
        "metadata": {
          "$ref": "#/definitions/Record<string,any>",
          "description": "Optional metadata for extensibility"
        },
        "quantificationMethod": {
          "description": "Quantification method to use\nThis allows flexibility in choosing different quantification approaches",
          "type": "string"
        },
        "referenceType": {
          "description": "Type of reference to support different reference strategies",
          "enum": [
            "component-based",
            "custom",
            "direct",
            "template-based"
          ],
          "type": "string"
        },
        "systemBasicEventId": {
          "description": "Reference to the basic event in systems-analysis",
          "type": "string"
        }
      },
      "required": [
        "id",
        "referenceType"
      ],
      "type": "object"
    },
    "QuantificationReferenceManager": {
      "description": "Utility class for managing quantification references\nThis provides methods but doesn't enforce a specific implementation",
      "type": "object"
    },
    "QuantificationReferenceRegistry": {
      "description": "Interface for a registry of quantification references",
      "properties": {
        "dataToReference": {
          "$ref": "#/definitions/Record<string,string>",
          "description": "Map of data analysis IDs to reference IDs for quick lookup"
        },
        "references": {
          "$ref": "#/definitions/Record<string,QuantificationReference>",
          "description": "Map of reference IDs to quantification references"
        },
        "systemToReference": {
          "$ref": "#/definitions/Record<string,string>",
          "description": "Map of system basic event IDs to reference IDs for quick lookup"
        }
      },
      "required": [
        "dataToReference",
        "references",
        "systemToReference"
      ],
      "type": "object"
    },
    "QuantificationWorkflowConfig": {
      "description": "Interface for configuring the quantification workflow",
      "properties": {
        "enableCaching": {
          "description": "Whether to cache quantification results",
          "type": "boolean"
        },
        "hooks": {
          "description": "Optional hooks for integrating with other systems",
          "properties": {
            "afterQuantification": {
              "$ref": "#/definitions/Function"
            },
            "beforeQuantification": {
              "$ref": "#/definitions/Function"
            }
          },
          "type": "object"
        },
        "missingReferenceHandling": {
          "description": "How to handle missing references",
          "enum": [
            "error",
            "ignore",
            "warn"
          ],
          "type": "string"
        },
        "primaryDirection": {
          "$ref": "#/definitions/QuantificationDirection",
          "description": "Primary direction for this workflow"
        },
        "validateReferences": {
          "description": "Whether to validate references during quantification",
          "type": "boolean"
        }
      },
      "required": [
        "primaryDirection"
      ],
      "type": "object"
    },
    "Record<string,QuantificationReference>": {
      "type": "object",
      "additionalProperties": {
        "type": "object",
        "description": "Value of type QuantificationReference associated with the key"
      }
    },
    "BasicEventReference": {
      "type": "string",
      "pattern": "^EVT-[A-Za-z0-9_-]+$",
      "description": "String matching pattern: ^EVT-[A-Za-z0-9_-]+$"
    },
    "FailureModeReference": {
      "type": "string",
      "pattern": "^FM-[A-Za-z0-9_-]+$",
      "description": "String matching pattern: ^FM-[A-Za-z0-9_-]+$"
    },
    "BaseUncertaintyAnalysis": {
      "description": "Base interface for uncertainty analysis across technical elements.\n\nThis interface provides a consistent structure for documenting uncertainty \npropagation methods and model uncertainties across different technical elements.",
      "properties": {
        "modelUncertainties": {
          "description": "Model uncertainties considered \nThe concept of identifying, describing, and defining the treatment approach\nfor model uncertainties is relevant across various technical elements of a PRA.",
          "items": {
            "properties": {
              "description": {
                "description": "Description of the uncertainty",
                "type": "string"
              },
              "impact": {
                "description": "Impact on the model",
                "type": "string"
              },
              "isQuantified": {
                "description": "Whether the uncertainty is quantified",
                "type": "boolean"
              },
              "treatmentApproach": {
                "description": "How the uncertainty is addressed",
                "type": "string"
              },
              "uncertaintyId": {
                "description": "Uncertainty ID",
                "type": "string"
              }
            },
            "required": [
              "description",
              "impact",
              "isQuantified",
              "treatmentApproach",
              "uncertaintyId"
            ],
            "type": "object"
          },
          "type": "array"
        },
        "numberOfSamples": {
          "description": "Number of samples if using simulation \nSpecific to simulation-based propagation methods (like Monte Carlo and Latin Hypercube)\nand is a general parameter for such methods.",
          "type": "number"
        },
        "propagationMethod": {
          "description": "Uncertainty propagation method \nDefines the method used to propagate uncertainty, which is a general concept\napplicable across different types of uncertainty analysis within a PRA.",
          "enum": [
            "ANALYTICAL",
            "LATIN_HYPERCUBE",
            "MONTE_CARLO",
            "OTHER"
          ],
          "type": "string"
        },
        "randomSeed": {
          "description": "Seed value for random number generator if using simulation \nUsed in simulation-based uncertainty propagation to ensure reproducibility\nor to control the random number generation process.",
          "type": "number"
        },
        "sensitivityStudies": {
          "description": "Sensitivity studies for unquantified uncertainties \nSensitivity analysis is a general technique used to assess the impact\nof parameter variations or uncertainties on the results of an analysis.",
          "items": {
            "$ref": "#/definitions/SensitivityStudy"
          },
          "type": "array"
        },
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        }
      },
      "required": [
        "modelUncertainties",
        "propagationMethod",
        "uuid"
      ],
      "type": "object"
    },
    "Record<string,[number,number]>": {
      "type": "object",
      "additionalProperties": {
        "type": "object",
        "description": "Value of type [number,number] associated with the key"
      }
    },
    "Record<string,unknown>": {
      "type": "object",
      "additionalProperties": {
        "type": "object",
        "description": "Value of type unknown associated with the key"
      }
    },
    "RiskMetricType": {
      "description": "Common risk metrics used in radiological consequence analysis and risk integration",
      "enum": [
        "INDIVIDUAL_EARLY_FATALITY_RISK",
        "INDIVIDUAL_LATENT_CANCER_FATALITY_RISK",
        "POPULATION_DOSE",
        "LAND_CONTAMINATION_AREA",
        "ECONOMIC_COST",
        "CUSTOM"
      ],
      "type": "string"
    },
    "RiskSignificanceCriteriaType": {
      "description": "Common risk significance criteria used in radiological consequence analysis and risk integration",
      "enum": [
        "QHO",
        "SAFETY_GOAL",
        "DESIGN_OBJECTIVE",
        "OTHER"
      ],
      "type": "string"
    },
    "ScreeningCriteria": {
      "description": "Standardized interface for screening criteria across technical elements.\n\nThis interface consolidates common patterns for screening criteria found in:\n- Initiating Event Analysis\n- Event Sequence Analysis\n- Plant Operating States Analysis\n- Hazard Analysis\n\nIt provides a consistent structure for documenting screening criteria\nwhile allowing for technical element-specific extensions.",
      "properties": {
        "basis": {
          "description": "Basis for screening criteria",
          "type": "string"
        },
        "damage_frequency_criterion": {
          "description": "Damage frequency screening criterion (if applicable)",
          "type": "number"
        },
        "elementSpecificProperties": {
          "$ref": "#/definitions/Record<string,unknown>",
          "description": "Technical element specific properties\nAllows for extension with properties specific to a technical element"
        },
        "frequency_criterion": {
          "description": "Frequency-based screening criterion (if applicable)",
          "type": "number"
        },
        "risk_criterion": {
          "description": "Risk-based screening criterion (if applicable)",
          "type": "number"
        },
        "screened_out_elements": {
          "description": "List of screened-out elements",
          "items": {
            "properties": {
              "element_id": {
                "description": "ID of the screened-out element",
                "type": "string"
              },
              "justification": {
                "description": "Detailed justification for screening decision",
                "type": "string"
              },
              "reason": {
                "description": "Reason for screening out",
                "type": "string"
              }
            },
            "required": [
              "element_id",
              "justification",
              "reason"
            ],
            "type": "object"
          },
          "type": "array"
        }
      },
      "required": [
        "basis",
        "screened_out_elements"
      ],
      "type": "object"
    },
    "ScreeningStatus": {
      "description": "Standardized enum for screening status across technical elements.\n\nThis enum provides consistent categorization of screening statuses\nfor various elements that may be screened in or out of detailed analysis.",
      "enum": [
        "RETAINED",
        "SCREENED_OUT",
        "MERGED",
        "FULL_ANALYSIS",
        "QUALITATIVE_ANALYSIS"
      ],
      "type": "string"
    },
    "SensitivityStudy": {
      "description": "Standardized interface for sensitivity studies across technical elements.\n\nThis interface consolidates common patterns for sensitivity studies found in:\n- Data Analysis\n- Event Sequence Analysis\n- Initiating Event Analysis\n\nIt provides a consistent structure for documenting sensitivity studies\nwhile allowing for technical element-specific extensions.",
      "properties": {
        "description": {
          "description": "Description of the sensitivity study",
          "type": "string"
        },
        "elementSpecificProperties": {
          "$ref": "#/definitions/Record<string,unknown>",
          "description": "Technical element specific properties\nAllows for extension with properties specific to a technical element"
        },
        "impact": {
          "description": "Impact on analysis outcomes",
          "type": "string"
        },
        "insights": {
          "description": "Insights gained from the study",
          "type": "string"
        },
        "modelUncertaintyId": {
          "description": "Reference to the model uncertainty being studied",
          "type": "string"
        },
        "name": {
          "description": "Name or title of the sensitivity study",
          "type": "string"
        },
        "parameterRanges": {
          "$ref": "#/definitions/Record<string,[number,number]>",
          "description": "Range of variation for each parameter\nRecord where key is parameter name and value is [min, max] tuple"
        },
        "results": {
          "description": "Results of the sensitivity study",
          "type": "string"
        },
        "uuid": {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "format",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "format": {
                      "const": "uuid",
                      "type": "string"
                    }
                  },
                  "required": [
                    "format"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "/^(?:urn:uuid:)?[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12}$/i.test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "uuid",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        },
        "variedParameters": {
          "description": "Parameters being varied in the study",
          "items": {
            "type": "string"
          },
          "type": "array"
        }
      },
      "required": [
        "description",
        "parameterRanges",
        "uuid",
        "variedParameters"
      ],
      "type": "object"
    },
    "SuccessCriteriaId": {
      "allOf": [
        {
          "properties": {
            "typia.tag": {
              "description": "This is a dummy property for compilation.\n\nIt does not mean anything in runtime.",
              "properties": {
                "exclusive": {
                  "items": [
                    {
                      "const": "format",
                      "type": "string"
                    },
                    {
                      "const": "pattern",
                      "type": "string"
                    }
                  ],
                  "maxItems": 2,
                  "minItems": 2,
                  "type": "array"
                },
                "kind": {
                  "const": "pattern",
                  "type": "string"
                },
                "schema": {
                  "properties": {
                    "pattern": {
                      "const": "^SC-[A-Z0-9-]+$",
                      "type": "string"
                    }
                  },
                  "required": [
                    "pattern"
                  ],
                  "type": "object"
                },
                "target": {
                  "const": "string",
                  "type": "string"
                },
                "validate": {
                  "const": "RegExp(\"^SC-[A-Z0-9-]+$\").test($input)",
                  "type": "string"
                },
                "value": {
                  "const": "^SC-[A-Z0-9-]+$",
                  "type": "string"
                }
              },
              "required": [
                "exclusive",
                "kind",
                "schema",
                "target",
                "validate",
                "value"
              ],
              "type": "object"
            }
          },
          "type": "object"
        },
        {
          "type": "string"
        }
      ],
      "description": "Type for success criteria IDs.\nFormat: SC-[SYSTEM]-[NUMBER]\nExample: SC-RCIC-001"
    },
    "VersionInfo": {
      "description": "Version information for a technical element",
      "properties": {
        "deprecatedFields": {
          "description": "Fields that have been deprecated",
          "items": {
            "type": "string"
          },
          "type": "array"
        },
        "deprecatedInterfaces": {
          "description": "Interfaces that have been deprecated",
          "items": {
            "type": "string"
          },
          "type": "array"
        },
        "lastUpdated": {
          "description": "Date when the element was last updated",
          "type": "string"
        },
        "schemaVersion": {
          "description": "Schema version this element follows",
          "type": "string"
        },
        "version": {
          "description": "Semantic version of the element",
          "type": "string"
        }
      },
      "required": [
        "lastUpdated",
        "schemaVersion",
        "version"
      ],
      "type": "object"
    }
  }
}