# Idea Work Flow Project - n8n 노드 정보

## WF1_L1_수집

```json
{
  "nodes": [
    {
      "parameters": {
        "updates": [
          "message"
        ],
        "additionalFields": {}
      },
      "id": "tg_trigger",
      "name": "Telegram Trigger",
      "type": "n8n-nodes-base.telegramTrigger",
      "typeVersion": 1.2,
      "position": [
        0,
        592
      ],
      "webhookId": "2e31e5cb-f5c6-494b-b100-85ff7d63b03e",
      "credentials": {
        "telegramApi": {
          "id": "4gjTlJ5D09UGrusa",
          "name": "Telegram account"
        }
      }
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "version": 3,
            "leftValue": "",
            "caseSensitive": true,
            "typeValidation": "strict"
          },
          "conditions": [
            {
              "id": "if-text-check",
              "leftValue": "={{ $json.message?.text }}",
              "rightValue": "",
              "operator": {
                "type": "string",
                "operation": "notEmpty",
                "singleValue": true
              }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      },
      "id": "if_text",
      "name": "IF: 텍스트 확인",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.3,
      "position": [
        224,
        592
      ]
    },
    {
      "parameters": {
        "rules": {
          "values": [
            {
              "conditions": {
                "options": {
                  "caseSensitive": true,
                  "leftValue": "",
                  "typeValidation": "strict",
                  "version": 3
                },
                "conditions": [
                  {
                    "id": "sw-0",
                    "leftValue": "={{ $json.message.text }}",
                    "rightValue": "^승인: ",
                    "operator": {
                      "type": "string",
                      "operation": "regex"
                    }
                  }
                ],
                "combinator": "and"
              },
              "renameOutput": true,
              "outputKey": "승인"
            },
            {
              "conditions": {
                "options": {
                  "caseSensitive": true,
                  "leftValue": "",
                  "typeValidation": "strict",
                  "version": 3
                },
                "conditions": [
                  {
                    "id": "sw-1",
                    "leftValue": "={{ $json.message.text }}",
                    "rightValue": "^보류: ",
                    "operator": {
                      "type": "string",
                      "operation": "regex"
                    }
                  }
                ],
                "combinator": "and"
              },
              "renameOutput": true,
              "outputKey": "보류"
            },
            {
              "conditions": {
                "options": {
                  "caseSensitive": true,
                  "leftValue": "",
                  "typeValidation": "strict",
                  "version": 3
                },
                "conditions": [
                  {
                    "id": "sw-2",
                    "leftValue": "={{ $json.message.text }}",
                    "rightValue": "^무시: ",
                    "operator": {
                      "type": "string",
                      "operation": "regex"
                    }
                  }
                ],
                "combinator": "and"
              },
              "renameOutput": true,
              "outputKey": "무시"
            },
            {
              "conditions": {
                "options": {
                  "caseSensitive": true,
                  "leftValue": "",
                  "typeValidation": "strict",
                  "version": 3
                },
                "conditions": [
                  {
                    "id": "sw-3",
                    "leftValue": "={{ $json.message.text }}",
                    "rightValue": "^브리프: ",
                    "operator": {
                      "type": "string",
                      "operation": "regex"
                    }
                  }
                ],
                "combinator": "and"
              },
              "renameOutput": true,
              "outputKey": "브리프"
            },
            {
              "conditions": {
                "options": {
                  "caseSensitive": true,
                  "leftValue": "",
                  "typeValidation": "strict",
                  "version": 3
                },
                "conditions": [
                  {
                    "id": "sw-4",
                    "leftValue": "={{ $json.message.text }}",
                    "rightValue": "^열린고리$",
                    "operator": {
                      "type": "string",
                      "operation": "regex"
                    }
                  }
                ],
                "combinator": "and"
              },
              "renameOutput": true,
              "outputKey": "열린고리"
            }
          ]
        },
        "options": {
          "fallbackOutput": "extra",
          "renameFallbackOutput": "새 아이디어"
        }
      },
      "id": "switch_cmd",
      "name": "Switch: 명령어 분기",
      "type": "n8n-nodes-base.switch",
      "typeVersion": 3.4,
      "position": [
        448,
        400
      ]
    },
    {
      "parameters": {
        "operation": "update",
        "tableId": "ideas",
        "filters": {
          "conditions": [
            {
              "keyName": "id",
              "condition": "eq",
              "keyValue": "={{ $json.message.text.replace(/^승인:\\s*/, '').trim() }}"
            }
          ]
        },
        "dataToSend": "defineBelow",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "status",
              "fieldValue": "approved"
            }
          ]
        }
      },
      "id": "sb_approve",
      "name": "Supabase: 승인 UPDATE",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        736,
        0
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "operation": "update",
        "tableId": "ideas",
        "filters": {
          "conditions": [
            {
              "keyName": "id",
              "condition": "eq",
              "keyValue": "={{ $json.message.text.replace(/^보류:\\s*/, '').trim() }}"
            }
          ]
        },
        "dataToSend": "defineBelow",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "status",
              "fieldValue": "on_hold"
            }
          ]
        }
      },
      "id": "sb_hold",
      "name": "Supabase: 보류 UPDATE",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        736,
        192
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "operation": "update",
        "tableId": "ideas",
        "filters": {
          "conditions": [
            {
              "keyName": "id",
              "condition": "eq",
              "keyValue": "={{ $json.message.text.replace(/^무시:\\s*/, '').trim() }}"
            }
          ]
        },
        "dataToSend": "defineBelow",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "status",
              "fieldValue": "rejected"
            }
          ]
        }
      },
      "id": "sb_reject",
      "name": "Supabase: 무시 UPDATE",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        736,
        384
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "chatId": "={{ $('Telegram Trigger').item.json.message.chat.id }}",
        "text": "={{ '✅ 승인 처리 완료\\nID: ' + $('Telegram Trigger').first().json.message.text.replace(/^승인:\\s*/, '').trim() }}",
        "additionalFields": {}
      },
      "id": "tg_approve_ok",
      "name": "Telegram: 승인 확인",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        1024,
        0
      ],
      "webhookId": "79a77920-90b4-4e06-ac9d-0dd8bc338fd4",
      "credentials": {
        "telegramApi": {
          "id": "4gjTlJ5D09UGrusa",
          "name": "Telegram account"
        }
      }
    },
    {
      "parameters": {
        "chatId": "={{ $('Telegram Trigger').item.json.message.chat.id }}",
        "text": "={{ '⏸️ 보류 처리 완료\\nID: ' + $('Telegram Trigger').first().json.message.text.replace(/^보류:\\s*/, '').trim() }}",
        "additionalFields": {}
      },
      "id": "tg_hold_ok",
      "name": "Telegram: 보류 확인",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        1024,
        192
      ],
      "webhookId": "40a15480-bde1-4097-94a1-9a20297d3aab",
      "credentials": {
        "telegramApi": {
          "id": "4gjTlJ5D09UGrusa",
          "name": "Telegram account"
        }
      }
    },
    {
      "parameters": {
        "chatId": "={{ $('Telegram Trigger').item.json.message.chat.id }}",
        "text": "={{ '🗑️ 무시 처리 완료\\nID: ' + $('Telegram Trigger').first().json.message.text.replace(/^무시:\\s*/, '').trim() }}",
        "additionalFields": {}
      },
      "id": "tg_reject_ok",
      "name": "Telegram: 무시 확인",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        1024,
        384
      ],
      "webhookId": "b6de71aa-711e-4d3a-82ea-087f58cfffbd",
      "credentials": {
        "telegramApi": {
          "id": "4gjTlJ5D09UGrusa",
          "name": "Telegram account"
        }
      }
    },
    {
      "parameters": {
        "workflowId": {
          "__rl": true,
          "value": "WF6_WORKFLOW_ID_HERE",
          "mode": "id"
        },
        "workflowInputs": {
          "mappingMode": "defineBelow",
          "value": {},
          "matchingColumns": [],
          "schema": [],
          "attemptToConvertTypes": false,
          "convertFieldsToString": true
        },
        "options": {}
      },
      "id": "exec_wf6",
      "name": "Execute WF6: 브리프",
      "type": "n8n-nodes-base.executeWorkflow",
      "typeVersion": 1.3,
      "position": [
        736,
        576
      ]
    },
    {
      "parameters": {
        "workflowId": {
          "__rl": true,
          "value": "WF7_WORKFLOW_ID_HERE",
          "mode": "id"
        },
        "workflowInputs": {
          "mappingMode": "defineBelow",
          "value": {}
        },
        "options": {}
      },
      "id": "exec_wf7",
      "name": "Execute WF7: 열린고리",
      "type": "n8n-nodes-base.executeWorkflow",
      "typeVersion": 1.3,
      "position": [
        736,
        768
      ]
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "={{ $('Telegram Trigger').first().json.message.text }}",
        "options": {
          "systemMessage": "당신은 아이디어 분류 전문가입니다.\n입력 텍스트를 분석하여 반드시 아래 형식의 JSON만 출력하세요.\n마크다운 코드블록(```), 설명, 부가 텍스트는 절대 포함하지 마세요.\n오직 JSON 객체만 출력하세요.\n\n출력 형식:\n{\"title\": \"아이디어 제목 (20자 이내)\", \"summary\": \"핵심을 담은 한 줄 요약\", \"tags\": [\"태그1\", \"태그2\"], \"confidence\": 3}\n\n필드 규칙:\n- title: 20자 이내 한국어 제목\n- summary: 50자 이내 한 줄 요약\n- tags: 관련 키워드 2~4개 배열\n- confidence: 아이디어 구체성 점수 1(매우 추상) ~ 5(매우 구체) 정수"
        }
      },
      "id": "ai_agent",
      "name": "AI Agent: L1 분류",
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3.1,
      "position": [
        1472,
        1344
      ],
      "onError": "continueRegularOutput"
    },
    {
      "parameters": {
        "options": {}
      },
      "id": "deepseek_model",
      "name": "DeepSeek Chat Model",
      "type": "@n8n/n8n-nodes-langchain.lmChatDeepSeek",
      "typeVersion": 1,
      "position": [
        1456,
        1568
      ],
      "credentials": {
        "deepSeekApi": {
          "id": "RIH00qQ7fPvuYaWv",
          "name": "DeepSeek account"
        }
      }
    },
    {
      "parameters": {
        "jsCode": "const idea_id = 'id-' + Math.random().toString(36).substring(2, 15);\n\n// ── 1단계: AI Agent 출력 원문 확보 ──────────────────────────────\nconst rawOutput = $json.output || $json.text || $json.response || '';\n\n// ── 2단계: JSON 파싱 시도 (마크다운 코드블록 제거 포함) ──────────\nlet parsed = null;\ntry {\n  // 마크다운 코드블록(```json ... ``` 또는 ``` ... ```) 제거\n  const stripped = typeof rawOutput === 'string'\n    ? rawOutput.replace(/```json\\s*/gi, '').replace(/```\\s*/g, '').trim()\n    : '';\n\n  if (stripped) {\n    // 중괄호로 감싸인 첫 번째 JSON 블록 추출\n    const match = stripped.match(/\\{[\\s\\S]*\\}/);\n    if (match) {\n      parsed = JSON.parse(match[0]);\n    }\n  }\n} catch (e) {\n  // 파싱 실패 시 parsed는 null 유지\n}\n\n// ── 3단계: 이미 객체인 경우 직접 사용 ────────────────────────────\nif (!parsed && typeof rawOutput === 'object' && rawOutput !== null) {\n  parsed = rawOutput;\n}\n\n// ── 4단계: 필드 추출 (fallback 포함) ────────────────────────────\nconst originalText = $('Telegram Trigger').first().json.message.text || '';\n\nconst title      = (parsed && parsed.title)      || originalText.slice(0, 20) || '제목 없음';\nconst summary    = (parsed && parsed.summary)    || originalText.slice(0, 50) || '요약 없음';\nconst tags       = (parsed && Array.isArray(parsed.tags) && parsed.tags.length > 0)\n                    ? parsed.tags : ['기타'];\nconst confidence = (parsed && typeof parsed.confidence === 'number'\n                    && parsed.confidence >= 1 && parsed.confidence <= 5)\n                    ? Math.round(parsed.confidence) : 3;\n\n// ── 5단계: 출력 조립 ─────────────────────────────────────────────\nconst domain     = $env.DOMAIN || 'n8n.woosung.com';\nconst webChatUrl = `https://${domain}/?idea_id=${idea_id}&mode=expand`;\nconst chat_id    = $('Telegram Trigger').first().json.message.chat.id;\n\nreturn [{\n  json: {\n    idea_id,\n    title,\n    summary,\n    tags,\n    confidence,\n    webChatUrl,\n    chat_id,\n    source_channel: 'telegram',\n    created_at: new Date().toISOString()\n  }\n}];"
      },
      "id": "code_uuid",
      "name": "Code: UUID + 딥링크",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        1824,
        1344
      ]
    },
    {
      "parameters": {
        "tableId": "ideas",
        "dataToSend": "defineBelow",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "id",
              "fieldValue": "={{ $json.idea_id }}"
            },
            {
              "fieldId": "title",
              "fieldValue": "={{ $json.title }}"
            },
            {
              "fieldId": "summary",
              "fieldValue": "={{ $json.summary }}"
            },
            {
              "fieldId": "tags",
              "fieldValue": "={{ $json.tags }}"
            },
            {
              "fieldId": "confidence",
              "fieldValue": "={{ $json.confidence }}"
            },
            {
              "fieldId": "level",
              "fieldValue": "L1"
            },
            {
              "fieldId": "status",
              "fieldValue": "inbox"
            },
            {
              "fieldId": "source_channel",
              "fieldValue": "telegram"
            },
            {
              "fieldId": "created_at",
              "fieldValue": "={{ $json.created_at }}"
            }
          ]
        }
      },
      "id": "sb_ideas_insert",
      "name": "Supabase: ideas INSERT",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        2048,
        1344
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "tableId": "idea_events",
        "dataToSend": "defineBelow",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "idea_id",
              "fieldValue": "={{ $node[\"Supabase: ideas INSERT\"].json.id }}"
            },
            {
              "fieldId": "event_type",
              "fieldValue": "created"
            },
            {
              "fieldId": "to_status",
              "fieldValue": "inbox"
            },
            {
              "fieldId": "actor",
              "fieldValue": "system"
            },
            {
              "fieldId": "interface",
              "fieldValue": "telegram"
            }
          ]
        }
      },
      "id": "sb_events_insert",
      "name": "Supabase: idea_events INSERT",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        2272,
        1344
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "workflowId": {
          "__rl": true,
          "value": "WF5_WORKFLOW_ID_HERE",
          "mode": "id"
        },
        "workflowInputs": {
          "mappingMode": "defineBelow",
          "value": {}
        },
        "options": {}
      },
      "id": "exec_wf5",
      "name": "Execute WF5: 관계 탐지",
      "type": "n8n-nodes-base.executeWorkflow",
      "typeVersion": 1.3,
      "position": [
        2496,
        1248
      ],
      "onError": "continueRegularOutput"
    },
    {
      "parameters": {
        "workflowId": {
          "__rl": true,
          "value": "WF4_WORKFLOW_ID_HERE",
          "mode": "id"
        },
        "workflowInputs": {
          "mappingMode": "defineBelow",
          "value": {}
        },
        "options": {}
      },
      "id": "exec_wf4",
      "name": "Execute WF4: 임베딩 저장",
      "type": "n8n-nodes-base.executeWorkflow",
      "typeVersion": 1.3,
      "position": [
        2496,
        1440
      ]
    },
    {
      "parameters": {
        "chatId": {
          "__rl": true,
          "value": "={{ $json.chat_id }}",
          "mode": "expression"
        },
        "text": "={{ '✅ L1 정리 완료\\n\\n📌 제목: ' + $json.title + '\\n📝 요약: ' + $json.summary + '\\n🏷️ 태그: ' + ($json.tags ? $json.tags.join(', ') : '') + '\\n⭐ 구체성: ' + $json.confidence + '/5\\n\\n🖥️ PC/태블릿에서 확장:\\n' + $json.webChatUrl + '\\n\\n또는: 보류: ' + $json.idea_id }}",
        "additionalFields": {}
      },
      "id": "tg_l1_done",
      "name": "Telegram: L1 완료 메시지",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        2720,
        1440
      ],
      "webhookId": "4f2ed1ba-b727-4ff6-960a-6c6b0f4f8546",
      "credentials": {
        "telegramApi": {
          "id": "4gjTlJ5D09UGrusa",
          "name": "Telegram account"
        }
      }
    },
    {
      "parameters": {},
      "id": "error_trigger",
      "name": "Error Trigger",
      "type": "n8n-nodes-base.errorTrigger",
      "typeVersion": 1,
      "position": [
        0,
        1680
      ]
    },
    {
      "parameters": {
        "chatId": {
          "__rl": true,
          "value": "={{ $env.TELEGRAM_ADMIN_CHAT_ID }}",
          "mode": "expression"
        },
        "text": "={{ '❌ WF1 오류 발생\\n\\n워크플로우: ' + $json.workflow.name + '\\n노드: ' + $json.execution.lastNodeExecuted + '\\n오류: ' + $json.execution.error.message }}",
        "additionalFields": {}
      },
      "id": "tg_error",
      "name": "Telegram: 오류 알림",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        224,
        1680
      ],
      "webhookId": "7c9fc68f-de1b-4c6d-ad11-dfffb27aaef7",
      "credentials": {
        "telegramApi": {
          "id": "4gjTlJ5D09UGrusa",
          "name": "Telegram account"
        }
      }
    },
    {
      "parameters": {
        "chatId": {
          "__rl": true,
          "value": "={{ $json.message.chat.id }}",
          "mode": "expression"
        },
        "text": "⚠️ 텍스트를 입력해 주세요.\n(사진·스티커·음성은 현재 미지원입니다)",
        "additionalFields": {}
      },
      "id": "tg_no_text",
      "name": "Telegram: 텍스트 없음",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        448,
        720
      ],
      "webhookId": "9b021e1b-a40f-4c28-bd34-372e69f56668",
      "credentials": {
        "telegramApi": {
          "id": "4gjTlJ5D09UGrusa",
          "name": "Telegram account"
        }
      }
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "={{ $('Telegram Trigger').first().json.message.text }}",
        "options": {
          "systemMessage": "당신은 텔레그램 메시지 분류기입니다.\n입력 텍스트를 아래 3가지 중 하나로만 분류하세요.\n\n- \"idea\"        : 아이디어, 메모, 기획, 문제 제기, 제품·서비스 아이디어\n- \"bad_command\" : 승인/보류/무시/브리프/열린고리 관련이지만 형식 오류\n- \"noise\"       : 인사말, 테스트, 감탄사, 의미없는 텍스트\n\n반드시 JSON만 반환:\n{\"type\": \"idea\"|\"bad_command\"|\"noise\", \"reason\": \"한 줄 설명\"}"
        }
      },
      "id": "ai_intent",
      "name": "AI Agent: Intent Classifier",
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3.1,
      "position": [
        672,
        1072
      ],
      "onError": "continueRegularOutput"
    },
    {
      "parameters": {
        "modelName": "models/gemini-2.5-flash-lite",
        "options": {}
      },
      "id": "gemini_model",
      "name": "Gemini Chat Model",
      "type": "@n8n/n8n-nodes-langchain.lmChatGoogleGemini",
      "typeVersion": 1,
      "position": [
        752,
        1296
      ],
      "credentials": {
        "googlePalmApi": {
          "id": "1y87LfUvd3QG5CQW",
          "name": "Google Gemini(SyncDigm) Api account"
        }
      }
    },
    {
      "parameters": {
        "mode": "runOnceForEachItem",
        "jsCode": "const raw = $json.output || $json.text || $json.response || \"\";\ntry {\n  const match = raw.match(/\\{.*\\}/s);\n  const parsed = JSON.parse(match ? match[0] : \"{}\");\n  return {\n    type: parsed.type || \"idea\",\n    reason: parsed.reason || \"\"\n  };\n} catch (e) {\n  return [{ json: { type: \"idea\", reason: \"parse_failed_fallback\" } }];\n}"
      },
      "id": "code_intent",
      "name": "Code: Intent 파싱",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        1024,
        1072
      ]
    },
    {
      "parameters": {
        "rules": {
          "values": [
            {
              "conditions": {
                "options": {
                  "caseSensitive": true,
                  "leftValue": "",
                  "typeValidation": "strict",
                  "version": 3
                },
                "conditions": [
                  {
                    "id": "sw-int-0",
                    "leftValue": "={{ $json.type }}",
                    "rightValue": "bad_command",
                    "operator": {
                      "type": "string",
                      "operation": "equals"
                    }
                  }
                ],
                "combinator": "and"
              },
              "renameOutput": true,
              "outputKey": "bad_command"
            },
            {
              "conditions": {
                "options": {
                  "caseSensitive": true,
                  "leftValue": "",
                  "typeValidation": "strict",
                  "version": 3
                },
                "conditions": [
                  {
                    "id": "sw-int-1",
                    "leftValue": "={{ $json.type }}",
                    "rightValue": "noise",
                    "operator": {
                      "type": "string",
                      "operation": "equals"
                    }
                  }
                ],
                "combinator": "and"
              },
              "renameOutput": true,
              "outputKey": "noise"
            }
          ]
        },
        "options": {
          "fallbackOutput": "extra",
          "renameFallbackOutput": "idea"
        }
      },
      "id": "switch_intent",
      "name": "Switch: Intent 분기",
      "type": "n8n-nodes-base.switch",
      "typeVersion": 3.4,
      "position": [
        1248,
        1056
      ]
    },
    {
      "parameters": {
        "chatId": "={{ $('Telegram Trigger').item.json.message.chat.id }}",
        "text": "⚠️ 명령어 형식을 확인해 주세요.\n\n올바른 형식:\n• 승인: {아이디어 ID}\n• 보류: {아이디어 ID}\n• 무시: {아이디어 ID}\n• 브리프: {키워드 또는 ID}\n• 열린고리  (그대로 입력)\n\nID는 L1 완료 메시지에서 확인할 수 있어요.",
        "additionalFields": {}
      },
      "id": "tg_bad_cmd",
      "name": "Telegram: bad_command 안내",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        1536,
        864
      ],
      "webhookId": "30e95f46-9c4b-44f5-a6bf-eeb04b3a58de",
      "credentials": {
        "telegramApi": {
          "id": "4gjTlJ5D09UGrusa",
          "name": "Telegram account"
        }
      }
    },
    {
      "parameters": {
        "chatId": "={{ $('Telegram Trigger').item.json.message.chat.id }}",
        "text": "💬 아이디어로 인식하기 어렵네요. \n구체적인 아이디어나 메모를 입력해 주세요.  \n\n예시: \n• \"커피숍에서 로스팅 경험을 직접 파는 구독 서비스\" \n• \"앱에서 독서 속도 측정해서 북클럽 매칭해주는 기능\"  \n\n명령어 도움말: 브리프:{키워드} | 열린고리",
        "additionalFields": {}
      },
      "id": "b82bc520-a094-41df-b0fa-f7f8e299c3d6",
      "name": "Telegram: noise 안내",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        1536,
        1040
      ],
      "webhookId": "ad6bb0ca-ada6-495d-a86f-462f3b25dc62",
      "credentials": {
        "telegramApi": {
          "id": "4gjTlJ5D09UGrusa",
          "name": "Telegram account"
        }
      }
    }
  ],
  "connections": {
    "Telegram Trigger": {
      "main": [
        [
          {
            "node": "IF: 텍스트 확인",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "IF: 텍스트 확인": {
      "main": [
        [
          {
            "node": "Switch: 명령어 분기",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Telegram: 텍스트 없음",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Switch: 명령어 분기": {
      "main": [
        [
          {
            "node": "Supabase: 승인 UPDATE",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Supabase: 보류 UPDATE",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Supabase: 무시 UPDATE",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Execute WF6: 브리프",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Execute WF7: 열린고리",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "AI Agent: Intent Classifier",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: 승인 UPDATE": {
      "main": [
        [
          {
            "node": "Telegram: 승인 확인",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: 보류 UPDATE": {
      "main": [
        [
          {
            "node": "Telegram: 보류 확인",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: 무시 UPDATE": {
      "main": [
        [
          {
            "node": "Telegram: 무시 확인",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "AI Agent: L1 분류": {
      "main": [
        [
          {
            "node": "Code: UUID + 딥링크",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "DeepSeek Chat Model": {
      "ai_languageModel": [
        [
          {
            "node": "AI Agent: L1 분류",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "Code: UUID + 딥링크": {
      "main": [
        [
          {
            "node": "Supabase: ideas INSERT",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: ideas INSERT": {
      "main": [
        [
          {
            "node": "Supabase: idea_events INSERT",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: idea_events INSERT": {
      "main": [
        [
          {
            "node": "Execute WF5: 관계 탐지",
            "type": "main",
            "index": 0
          },
          {
            "node": "Execute WF4: 임베딩 저장",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Execute WF4: 임베딩 저장": {
      "main": [
        [
          {
            "node": "Telegram: L1 완료 메시지",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Error Trigger": {
      "main": [
        [
          {
            "node": "Telegram: 오류 알림",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "AI Agent: Intent Classifier": {
      "main": [
        [
          {
            "node": "Code: Intent 파싱",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Gemini Chat Model": {
      "ai_languageModel": [
        [
          {
            "node": "AI Agent: Intent Classifier",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "Code: Intent 파싱": {
      "main": [
        [
          {
            "node": "Switch: Intent 분기",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Switch: Intent 분기": {
      "main": [
        [
          {
            "node": "Telegram: bad_command 안내",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Telegram: noise 안내",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "AI Agent: L1 분류",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "pinData": {},
  "meta": {
    "templateCredsSetupCompleted": true,
    "instanceId": "e3e9f3a229a737a6f2b02bdf4155d794026607f8b17ea67779b22aae422553f9"
  }
}

```

<br>

---
---

<br>


## WF2_L2_구조화확장

```json
{
  "nodes": [
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "idea-load",
        "options": {}
      },
      "id": "wh_a",
      "name": "Webhook: 아이디어 로드",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2.1,
      "position": [
        0,
        208
      ],
      "webhookId": "idea-load-wh"
    },
    {
      "parameters": {
        "operation": "getAll",
        "tableId": "ideas",
        "limit": 1,
        "filters": {
          "conditions": [
            {
              "keyName": "id",
              "condition": "eq",
              "keyValue": "={{ $json.body.idea_id }}"
            }
          ]
        }
      },
      "id": "sb_ideas_a",
      "name": "Supabase: ideas 조회",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        240,
        208
      ],
      "credentials": {}
    },
    {
      "parameters": {
        "operation": "getAll",
        "tableId": "idea_contents",
        "returnAll": true,
        "filters": {
          "conditions": [
            {
              "keyName": "idea_id",
              "condition": "eq",
              "keyValue": "={{ $('Webhook: 아이디어 로드').first().json.body.idea_id }}"
            }
          ]
        }
      },
      "id": "sb_contents_a",
      "name": "Supabase: idea_contents 조회",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        464,
        208
      ],
      "credentials": {}
    },
    {
      "parameters": {
        "operation": "getAll",
        "tableId": "idea_versions",
        "limit": 3,
        "filters": {
          "conditions": [
            {
              "keyName": "idea_id",
              "condition": "eq",
              "keyValue": "={{ $('Webhook: 아이디어 로드').first().json.body.idea_id }}"
            }
          ]
        }
      },
      "id": "sb_versions_a",
      "name": "Supabase: idea_versions 조회",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        688,
        208
      ],
      "credentials": {}
    },
    {
      "parameters": {
        "operation": "update",
        "tableId": "ideas",
        "filters": {
          "conditions": [
            {
              "keyName": "id",
              "condition": "eq",
              "keyValue": "={{ $('Supabase: ideas 조회').first().json.id }}"
            }
          ]
        },
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "status",
              "fieldValue": "expanding"
            },
            {
              "fieldId": "webui_session_id",
              "fieldValue": "={{ $('Webhook: 아이디어 로드').first().json.body.session_id }}"
            },
            {
              "fieldId": "updated_at",
              "fieldValue": "={{ new Date().toISOString() }}"
            }
          ]
        }
      },
      "id": "sb_expanding",
      "name": "Supabase: ideas UPDATE (status='expanding')",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        912,
        208
      ],
      "credentials": {}
    },
    {
      "parameters": {
        "jsCode": "const idea = $('Supabase: ideas 조회').first()?.json || {};\nconst contents = $('Supabase: idea_contents 조회').all().map(item => item.json);\nconst versions = $('Supabase: idea_versions 조회').all().map(item => item.json);\nconst session_id = $('Webhook: 아이디어 로드').first().json.body.session_id;\nconst idea_id = $('Webhook: 아이디어 로드').first().json.body.idea_id;\nconst domain = $env.DOMAIN || 'chat.your-domain.com';\n\nconst systemPrompt = `당신은 아이디어 고도화 전문가입니다.\\n현재 작업 중인 아이디어:\\n- 제목: ${idea.title || idea_id}\\n- 현재 레벨: ${idea.level || 'L1'}\\n- 요약: ${idea.summary || ''}\\n- 현재 상태: ${idea.status || ''}\\n- 지금까지의 내용: ${JSON.stringify(contents)}\\nL2 수준으로 이 아이디어를 함께 구체화해 주세요.`;\n\nreturn [{\n  json: {\n    idea,\n    contents,\n    versions,\n    session_id,\n    idea_id,\n    systemPrompt,\n    domain\n  }\n}];"
      },
      "id": "code_ctx",
      "name": "Code: 컨텍스트 JSON 생성",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        1136,
        208
      ]
    },
    {
      "parameters": {
        "method": "POST",
        "url": "={{ 'https://chat.' + $env.DOMAIN + '/api/chat/completions' }}",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Authorization",
              "value": "={{ 'Bearer ' + $env.OPENWEBUI_API_KEY }}"
            },
            {
              "name": "Content-Type",
              "value": "application/json"
            }
          ]
        },
        "sendBody": true,
        "bodyParameters": {
          "parameters": [
            {
              "name": "session_id",
              "value": "={{ $json.session_id }}"
            },
            {
              "name": "system",
              "value": "={{ $json.systemPrompt }}"
            }
          ]
        },
        "options": {
          "response": {
            "response": {
              "responseFormat": "json"
            }
          }
        }
      },
      "id": "http_owui",
      "name": "HTTP: OpenWebUI 시스템 프롬프트",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [
        1120,
        208
      ]
    },
    {
      "parameters": {
        "chatId": {
          "__rl": true,
          "value": "={{ $env.TELEGRAM_ADMIN_CHAT_ID }}",
          "mode": "expression"
        },
        "text": "={{ '🖥️ Open WebUI 세션 준비 완료.\\n아이디어 컨텍스트가 로드되었습니다.\\n확장을 시작하세요 → https://chat.' + $env.DOMAIN }}",
        "additionalFields": {}
      },
      "id": "tg_a_ready",
      "name": "Telegram: 세션 준비 알림",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        1344,
        208
      ],
      "webhookId": "9fe9aeed-5def-45a7-b592-afd3f77a73b6",
      "credentials": {}
    },
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "idea-save-l2",
        "options": {}
      },
      "id": "wh_b",
      "name": "Webhook: L2 저장",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2.1,
      "position": [
        0,
        704
      ],
      "webhookId": "idea-save-l2-wh"
    },
    {
      "parameters": {
        "method": "POST",
        "url": "={{ $env.SUPABASE_URL + '/rest/v1/idea_contents' }}",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "apikey",
              "value": "={{ $env.SUPABASE_KEY }}"
            },
            {
              "name": "Authorization",
              "value": "={{ 'Bearer ' + $env.SUPABASE_KEY }}"
            },
            {
              "name": "Content-Type",
              "value": "application/json"
            },
            {
              "name": "Prefer",
              "value": "resolution=merge-duplicates,return=minimal"
            }
          ]
        },
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "={{ JSON.stringify({ idea_id: $json.body.idea_id, problem: $json.body.content.problem, target_user: $json.body.content.target_user, core_value: $json.body.content.core_value, solution: $json.body.content.solution, differentiator: $json.body.content.differentiator, risks: $json.body.content.risks, open_questions: $json.body.content.open_questions, next_actions: $json.body.content.next_actions, elaborated_via: 'open_webui', model_used: $json.body.model_used }) }}",
        "options": {}
      },
      "id": "http_b_upsert",
      "name": "HTTP: idea_contents UPSERT",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [
        240,
        704
      ]
    },
    {
      "parameters": {
        "operation": "update",
        "tableId": "ideas",
        "filters": {
          "conditions": [
            {
              "keyName": "id",
              "condition": "eq",
              "keyValue": "={{ $('Webhook: L2 저장').first().json.body.idea_id }}"
            }
          ]
        },
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldValue": "l2_ready"
            },
            {
              "fieldValue": "L2"
            },
            {
              "fieldValue": "={{ $('Webhook: L2 저장').first().json.body.session_id }}"
            },
            {
              "fieldValue": "={{ new Date().toISOString() }}"
            }
          ]
        }
      },
      "id": "sb_ideas_b",
      "name": "Supabase: ideas UPDATE",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        464,
        704
      ],
      "credentials": {}
    },
    {
      "parameters": {
        "tableId": "idea_versions",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldValue": "={{ $json.id }}"
            },
            {
              "fieldValue": "={{ $json.current_version + 1 }}"
            },
            {
              "fieldValue": "={{ JSON.stringify($('Webhook: L2 저장').first().json.body.content) }}"
            },
            {
              "fieldValue": "L2 구조화 완료 (Open WebUI)"
            },
            {
              "fieldValue": "open_webui"
            }
          ]
        }
      },
      "id": "sb_versions_b",
      "name": "Supabase: idea_versions INSERT",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        688,
        704
      ],
      "credentials": {}
    },
    {
      "parameters": {
        "tableId": "idea_events",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldValue": "={{ $json.idea_id }}"
            },
            {
              "fieldValue": "status_changed"
            },
            {
              "fieldValue": "expanding"
            },
            {
              "fieldValue": "l2_ready"
            },
            {
              "fieldValue": "open_webui"
            },
            {
              "fieldValue": "open_webui"
            }
          ]
        }
      },
      "id": "sb_events_b",
      "name": "Supabase: idea_events INSERT",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        912,
        560
      ],
      "credentials": {},
      "onError": "continueRegularOutput"
    },
    {
      "parameters": {
        "workflowId": {
          "__rl": true,
          "value": "WF4_WORKFLOW_ID_HERE",
          "mode": "id"
        },
        "workflowInputs": {
          "mappingMode": "defineBelow",
          "value": {
            "idea_id": "={{ $json.idea_id }}"
          },
          "matchingColumns": [],
          "schema": [],
          "attemptToConvertTypes": false,
          "convertFieldsToString": true
        },
        "options": {}
      },
      "id": "exec_wf4_b",
      "name": "Execute WF4: 임베딩 업데이트",
      "type": "n8n-nodes-base.executeWorkflow",
      "typeVersion": 1.3,
      "position": [
        912,
        704
      ]
    },
    {
      "parameters": {
        "chatId": {
          "__rl": true,
          "value": "={{ $env.TELEGRAM_ADMIN_CHAT_ID }}",
          "mode": "expression"
        },
        "text": "={{ '✅ L2 구조화 완료!\\n\\n📌 아이디어: ' + $('Supabase: ideas UPDATE').first().json.title + '\\n🤖 사용 모델: ' + $('Webhook: L2 저장').first().json.body.model_used + '\\n\\n승인하시겠습니까?\\n👍 승인: ' + $('Webhook: L2 저장').first().json.body.idea_id + '\\n⏸️ 보류: ' + $('Webhook: L2 저장').first().json.body.idea_id }}",
        "additionalFields": {}
      },
      "id": "tg_b_done",
      "name": "Telegram: L2 완료 + 승인 요청",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        1120,
        704
      ],
      "webhookId": "a7ae9ce8-b70b-4877-8a1c-ca95566df2f4",
      "credentials": {}
    }
  ],
  "connections": {
    "Webhook: 아이디어 로드": {
      "main": [
        [
          {
            "node": "Supabase: ideas 조회",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: ideas 조회": {
      "main": [
        [
          {
            "node": "Supabase: idea_contents 조회",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: idea_contents 조회": {
      "main": [
        [
          {
            "node": "Supabase: idea_versions 조회",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: idea_versions 조회": {
      "main": [
        [
          {
            "node": "Supabase: ideas UPDATE (status='expanding')",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: ideas UPDATE (status='expanding')": {
      "main": [
        [
          {
            "node": "Code: 컨텍스트 JSON 생성",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code: 컨텍스트 JSON 생성": {
      "main": [
        [
          {
            "node": "HTTP: OpenWebUI 시스템 프롬프트",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "HTTP: OpenWebUI 시스템 프롬프트": {
      "main": [
        [
          {
            "node": "Telegram: 세션 준비 알림",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Webhook: L2 저장": {
      "main": [
        [
          {
            "node": "HTTP: idea_contents UPSERT",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "HTTP: idea_contents UPSERT": {
      "main": [
        [
          {
            "node": "Supabase: ideas UPDATE",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: ideas UPDATE": {
      "main": [
        [
          {
            "node": "Supabase: idea_versions INSERT",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: idea_versions INSERT": {
      "main": [
        [
          {
            "node": "Supabase: idea_events INSERT",
            "type": "main",
            "index": 0
          },
          {
            "node": "Execute WF4: 임베딩 업데이트",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Execute WF4: 임베딩 업데이트": {
      "main": [
        [
          {
            "node": "Telegram: L2 완료 + 승인 요청",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "pinData": {},
  "meta": {
    "instanceId": "e3e9f3a229a737a6f2b02bdf4155d794026607f8b17ea67779b22aae422553f9"
  }
}

```

<br>

---
---

<br>

## WF3_L3_고도화

```json
{
  "nodes": [
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "idea-refine-l3",
        "options": {}
      },
      "id": "wf3-01",
      "name": "Webhook Trigger",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2.1,
      "position": [
        0,
        304
      ],
      "webhookId": "639f3193-26b0-420d-a8c9-dc27f4b96023"
    },
    {
      "parameters": {
        "jsCode": "// Webhook: $json.idea_id 직접 참조\n// Telegram: $json.message.text = \"고도화: {uuid}\" 에서 파싱\nconst webhookId = $json.idea_id || $json.body?.idea_id;\nconst text = $json.message?.text || '';\nconst telegramMatch = text.match(/^고도화:\\s*([0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12})/i);\n\nconst idea_id = webhookId || (telegramMatch ? telegramMatch[1] : null);\n\nif (!idea_id) throw new Error('idea_id를 추출할 수 없습니다.');\n\nreturn [{\n  json: {\n    idea_id,\n    session_id: $json.session_id || $json.body?.session_id || null\n  }\n}];"
      },
      "id": "wf3-01a",
      "name": "Code: idea_id 정규화",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        256,
        304
      ]
    },
    {
      "parameters": {
        "operation": "update",
        "tableId": "ideas",
        "filters": {
          "conditions": [
            {
              "keyName": "id",
              "condition": "eq",
              "keyValue": "={{ $json.idea_id }}"
            }
          ]
        },
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "status",
              "fieldValue": "refining"
            },
            {
              "fieldId": "updated_at",
              "fieldValue": "={{ new Date().toISOString() }}"
            }
          ]
        }
      },
      "id": "wf3-01b",
      "name": "Supabase: ideas UPDATE (refining)",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        512,
        304
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "operation": "getAll",
        "tableId": "ideas",
        "returnAll": true,
        "filters": {
          "conditions": [
            {
              "keyName": "id",
              "condition": "eq",
              "keyValue": "={{ $('Code: idea_id 정규화').first().json.idea_id }}"
            }
          ]
        }
      },
      "id": "wf3-02",
      "name": "Supabase: ideas 조회",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        768,
        304
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "operation": "getAll",
        "tableId": "idea_contents",
        "returnAll": true,
        "filters": {
          "conditions": [
            {
              "keyName": "idea_id",
              "condition": "eq",
              "keyValue": "={{ $('Code: idea_id 정규화').first().json.idea_id }}"
            }
          ]
        }
      },
      "id": "wf3-03",
      "name": "Supabase: idea_contents 조회",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        1024,
        304
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "jsCode": "const idea = $('Supabase: ideas 조회').first().json;\nconst contentsItems = $('Supabase: idea_contents 조회').all();\nconst contents = contentsItems.length > 0 ? contentsItems[0].json : {};\n\nconst baseContext = `아이디어 제목: ${idea.title || ''}\n요약: ${idea.summary || ''}\n문제: ${contents.problem || ''}\n대상 사용자: ${contents.target_user || ''}\n핵심 가치: ${contents.core_value || ''}\n해결 방식: ${contents.solution || ''}\n차별점: ${contents.differentiator || ''}\n리스크: ${contents.risks || ''}`;\n\nreturn [{\n  json: {\n    idea_id: idea.id,\n    idea_title: idea.title,\n    prompts: {\n      deepseek: baseContext + '\\n\\n강점, 약점, 리스크를 상세히 분석해주세요.',\n      gpt4o: baseContext + '\\n\\n시장 적합성과 실행 가능성을 평가해주세요.',\n      gemini: baseContext + '\\n\\n대안 접근법과 개선 방향을 제안해주세요.',\n      cohere: baseContext + '\\n\\n유사한 아이디어나 기존 솔루션과 비교 분석해주세요.'\n    }\n  }\n}];"
      },
      "id": "wf3-04",
      "name": "Code: 4개 프롬프트 생성",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        752,
        304
      ]
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.deepseek.com/v1/chat/completions",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Authorization",
              "value": "=Bearer {{ $env.DEEPSEEK_API_KEY }}"
            },
            {
              "name": "Content-Type",
              "value": "application/json"
            }
          ]
        },
        "sendBody": true,
        "contentType": "raw",
        "rawContentType": "application/json",
        "body": "={{ JSON.stringify({model: 'deepseek-chat', messages: [{role: 'user', content: $json.prompts.deepseek}], max_tokens: 2000}) }}",
        "options": {}
      },
      "id": "wf3-05",
      "name": "HTTP: DeepSeek API",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [
        1008,
        0
      ],
      "onError": "continueRegularOutput"
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.openai.com/v1/chat/completions",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Authorization",
              "value": "=Bearer {{ $env.OPENAI_API_KEY }}"
            },
            {
              "name": "Content-Type",
              "value": "application/json"
            }
          ]
        },
        "sendBody": true,
        "contentType": "raw",
        "rawContentType": "application/json",
        "body": "={{ JSON.stringify({model: 'gpt-4o', messages: [{role: 'user', content: $json.prompts.gpt4o}], max_tokens: 2000}) }}",
        "options": {}
      },
      "id": "wf3-06",
      "name": "HTTP: GPT-4o API",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [
        1008,
        208
      ],
      "onError": "continueRegularOutput"
    },
    {
      "parameters": {
        "method": "POST",
        "url": "={{ 'https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=' + $env.GOOGLE_API_KEY }}",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Content-Type",
              "value": "application/json"
            }
          ]
        },
        "sendBody": true,
        "contentType": "raw",
        "rawContentType": "application/json",
        "body": "={{ JSON.stringify({contents: [{parts: [{text: $json.prompts.gemini}]}]}) }}",
        "options": {}
      },
      "id": "wf3-07",
      "name": "HTTP: Gemini API",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [
        1008,
        400
      ],
      "onError": "continueRegularOutput"
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.cohere.com/v1/chat",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Authorization",
              "value": "=Bearer {{ $env.COHERE_API_KEY }}"
            },
            {
              "name": "Content-Type",
              "value": "application/json"
            }
          ]
        },
        "sendBody": true,
        "contentType": "raw",
        "rawContentType": "application/json",
        "body": "={{ JSON.stringify({model: 'command-r', message: $json.prompts.cohere}) }}",
        "options": {}
      },
      "id": "wf3-08",
      "name": "HTTP: Cohere API",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [
        1008,
        608
      ],
      "onError": "continueRegularOutput"
    },
    {
      "parameters": {
        "tableId": "idea_ai_rounds",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "idea_id",
              "fieldValue": "={{ $('Code: 4개 프롬프트 생성').first().json.idea_id }}"
            },
            {
              "fieldId": "ai_source",
              "fieldValue": "deepseek"
            },
            {
              "fieldId": "prompt",
              "fieldValue": "={{ $('Code: 4개 프롬프트 생성').first().json.prompts.deepseek }}"
            },
            {
              "fieldId": "response",
              "fieldValue": "={{ $json.choices[0].message.content }}"
            },
            {
              "fieldId": "interface",
              "fieldValue": "open_webui"
            }
          ]
        }
      },
      "id": "wf3-09",
      "name": "Supabase: DeepSeek rounds INSERT",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        1280,
        0
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "tableId": "idea_ai_rounds",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "idea_id",
              "fieldValue": "={{ $('Code: 4개 프롬프트 생성').first().json.idea_id }}"
            },
            {
              "fieldId": "ai_source",
              "fieldValue": "gpt-4o"
            },
            {
              "fieldId": "prompt",
              "fieldValue": "={{ $('Code: 4개 프롬프트 생성').first().json.prompts.gpt4o }}"
            },
            {
              "fieldId": "response",
              "fieldValue": "={{ $json.choices[0].message.content }}"
            },
            {
              "fieldId": "interface",
              "fieldValue": "open_webui"
            }
          ]
        }
      },
      "id": "wf3-10",
      "name": "Supabase: GPT-4o rounds INSERT",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        1280,
        208
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "tableId": "idea_ai_rounds",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "idea_id",
              "fieldValue": "={{ $('Code: 4개 프롬프트 생성').first().json.idea_id }}"
            },
            {
              "fieldId": "ai_source",
              "fieldValue": "gemini"
            },
            {
              "fieldId": "prompt",
              "fieldValue": "={{ $('Code: 4개 프롬프트 생성').first().json.prompts.gemini }}"
            },
            {
              "fieldId": "response",
              "fieldValue": "={{ $json.candidates[0].content.parts[0].text }}"
            },
            {
              "fieldId": "interface",
              "fieldValue": "open_webui"
            }
          ]
        }
      },
      "id": "wf3-11",
      "name": "Supabase: Gemini rounds INSERT",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        1280,
        400
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "tableId": "idea_ai_rounds",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "idea_id",
              "fieldValue": "={{ $('Code: 4개 프롬프트 생성').first().json.idea_id }}"
            },
            {
              "fieldId": "ai_source",
              "fieldValue": "cohere"
            },
            {
              "fieldId": "prompt",
              "fieldValue": "={{ $('Code: 4개 프롬프트 생성').first().json.prompts.cohere }}"
            },
            {
              "fieldId": "response",
              "fieldValue": "={{ $json.text }}"
            },
            {
              "fieldId": "interface",
              "fieldValue": "open_webui"
            }
          ]
        }
      },
      "id": "wf3-12",
      "name": "Supabase: Cohere rounds INSERT",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        1280,
        608
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {},
      "id": "wf3-13",
      "name": "Merge 1 (DS+GPT)",
      "type": "n8n-nodes-base.merge",
      "typeVersion": 3.2,
      "position": [
        1552,
        112
      ]
    },
    {
      "parameters": {},
      "id": "wf3-14",
      "name": "Merge 2 (Gemini+Cohere)",
      "type": "n8n-nodes-base.merge",
      "typeVersion": 3.2,
      "position": [
        1552,
        512
      ]
    },
    {
      "parameters": {},
      "id": "wf3-15",
      "name": "Merge 3 (Final)",
      "type": "n8n-nodes-base.merge",
      "typeVersion": 3.2,
      "position": [
        1792,
        304
      ]
    },
    {
      "parameters": {
        "jsCode": "const items = $input.all();\nconst aggregated = {\n  idea_id: '',\n  idea_title: $('Code: 4개 프롬프트 생성').first().json.idea_title || '',\n  deepseek_result: '',\n  gpt4o_result: '',\n  gemini_result: '',\n  cohere_result: ''\n};\n\nfor (const item of items) {\n  const src = item.json.ai_source || '';\n  const resp = item.json.response || '';\n  if (!aggregated.idea_id && item.json.idea_id) aggregated.idea_id = item.json.idea_id;\n  if (src === 'deepseek') aggregated.deepseek_result = resp;\n  else if (src === 'gpt-4o') aggregated.gpt4o_result = resp;\n  else if (src === 'gemini') aggregated.gemini_result = resp;\n  else if (src === 'cohere') aggregated.cohere_result = resp;\n}\n\nreturn [{ json: aggregated }];"
      },
      "id": "wf3-16",
      "name": "Code: Aggregate 결과",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        2032,
        304
      ]
    },
    {
      "parameters": {
        "text": "=4개 AI의 검토 결과를 바탕으로 종합 의견을 작성하세요:\n\nDeepSeek 분석:\n{{ $json.deepseek_result }}\n\nGPT-4o 분석:\n{{ $json.gpt4o_result }}\n\nGemini 분석:\n{{ $json.gemini_result }}\n\nCohere RAG:\n{{ $json.cohere_result }}\n\n다음 항목으로 정리해주세요:\n1. 핵심 강점 (합의된 사항)\n2. 주요 리스크 (공통 지적 사항)\n3. 개선 방향 (가장 유용한 제안)\n4. 최종 권고사항",
        "options": {
          "systemMessage": "당신은 아이디어 분석 전문가입니다. 여러 AI 모델의 검토 결과를 종합하여 명확하고 실행 가능한 최종 의견을 작성합니다. 한국어로 응답하세요."
        }
      },
      "id": "wf3-17",
      "name": "AI Agent: GPT-4o 종합",
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3.1,
      "position": [
        2272,
        304
      ]
    },
    {
      "parameters": {
        "model": "gpt-4o",
        "builtInTools": {},
        "options": {}
      },
      "id": "wf3-18",
      "name": "OpenAI Chat Model",
      "type": "@n8n/n8n-nodes-langchain.lmChatOpenAi",
      "typeVersion": 1.3,
      "position": [
        2272,
        512
      ],
      "credentials": {
        "openAiApi": {
          "id": "akf0jQaDNag5Y753",
          "name": "OpenAI account"
        }
      }
    },
    {
      "parameters": {
        "operation": "update",
        "tableId": "ideas",
        "filters": {
          "conditions": [
            {
              "keyName": "id",
              "condition": "eq",
              "keyValue": "={{ $('Code: idea_id 정규화').first().json.idea_id }}"
            }
          ]
        },
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "status",
              "fieldValue": "l3_ready"
            },
            {
              "fieldId": "level",
              "fieldValue": "L3"
            },
            {
              "fieldId": "updated_at",
              "fieldValue": "={{ new Date().toISOString() }}"
            }
          ]
        }
      },
      "id": "wf3-18b",
      "name": "Supabase: ideas UPDATE (l3_ready)",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        2512,
        304
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "tableId": "idea_events",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "idea_id",
              "fieldValue": "={{ $json.id }}"
            },
            {
              "fieldId": "event_type",
              "fieldValue": "l3_review_completed"
            },
            {
              "fieldId": "from_status",
              "fieldValue": "refining"
            },
            {
              "fieldId": "to_status",
              "fieldValue": "l3_ready"
            },
            {
              "fieldId": "actor",
              "fieldValue": "system"
            },
            {
              "fieldId": "interface",
              "fieldValue": "open_webui"
            },
            {
              "fieldId": "detail",
              "fieldValue": "={{ $('AI Agent: GPT-4o 종합').first().json.output }}"
            }
          ]
        }
      },
      "id": "wf3-19",
      "name": "Supabase: idea_events INSERT",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        2512,
        304
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "method": "POST",
        "url": "={{ 'https://chat.' + $env.DOMAIN + '/api/chat/completions' }}",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Authorization",
              "value": "=Bearer {{ $env.OPENWEBUI_API_KEY }}"
            },
            {
              "name": "Content-Type",
              "value": "application/json"
            }
          ]
        },
        "sendBody": true,
        "contentType": "raw",
        "rawContentType": "application/json",
        "body": "={{ JSON.stringify({session_id: $('Code: idea_id 정규화').first().json.session_id, messages: [{role: 'assistant', content: $('AI Agent: GPT-4o 종합').first().json.output}]}) }}",
        "options": {}
      },
      "id": "wf3-20",
      "name": "HTTP: OpenWebUI 결과 주입",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [
        2752,
        160
      ],
      "onError": "continueRegularOutput"
    },
    {
      "parameters": {
        "chatId": {
          "__rl": true,
          "value": "={{ $env.TELEGRAM_CHAT_ID }}",
          "mode": "expression"
        },
        "text": "=🔬 L3 교차 검토 완료!\n\n📌 아이디어: {{ $('Supabase: ideas UPDATE (l3_ready)').first().json.title }}\n✅ 검토 모델: DeepSeek / GPT-4o / Gemini / Cohere\n\nOpen WebUI에서 결과를 확인하세요:\n🔗 https://chat.{{ $env.DOMAIN }}/?idea_id={{ $('Supabase: ideas UPDATE (l3_ready)').first().json.id }}&mode=l3_results\n\n최종 확정:\n👍 승인: {{ $('Supabase: ideas UPDATE (l3_ready)').first().json.id }}\n⏸️ 보류: {{ $('Supabase: ideas UPDATE (l3_ready)').first().json.id }}",
        "additionalFields": {}
      },
      "id": "wf3-21",
      "name": "Telegram: L3 완료 알림",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        2752,
        464
      ],
      "webhookId": "2f8995df-55fe-4369-a87d-33a38d4d417c",
      "credentials": {
        "telegramApi": {
          "id": "QPyTvrz94fuAYCBK",
          "name": "Telegram account"
        }
      }
    }
  ],
  "connections": {
    "Webhook Trigger": {
      "main": [
        [
          {
            "node": "Code: idea_id 정규화",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code: idea_id 정규화": {
      "main": [
        [
          {
            "node": "Supabase: ideas UPDATE (refining)",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: ideas UPDATE (refining)": {
      "main": [
        [
          {
            "node": "Supabase: ideas 조회",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: ideas 조회": {
      "main": [
        [
          {
            "node": "Supabase: idea_contents 조회",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: idea_contents 조회": {
      "main": [
        [
          {
            "node": "Code: 4개 프롬프트 생성",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code: 4개 프롬프트 생성": {
      "main": [
        [
          {
            "node": "HTTP: DeepSeek API",
            "type": "main",
            "index": 0
          },
          {
            "node": "HTTP: GPT-4o API",
            "type": "main",
            "index": 0
          },
          {
            "node": "HTTP: Gemini API",
            "type": "main",
            "index": 0
          },
          {
            "node": "HTTP: Cohere API",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "HTTP: DeepSeek API": {
      "main": [
        [
          {
            "node": "Supabase: DeepSeek rounds INSERT",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "HTTP: GPT-4o API": {
      "main": [
        [
          {
            "node": "Supabase: GPT-4o rounds INSERT",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "HTTP: Gemini API": {
      "main": [
        [
          {
            "node": "Supabase: Gemini rounds INSERT",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "HTTP: Cohere API": {
      "main": [
        [
          {
            "node": "Supabase: Cohere rounds INSERT",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: DeepSeek rounds INSERT": {
      "main": [
        [
          {
            "node": "Merge 1 (DS+GPT)",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: GPT-4o rounds INSERT": {
      "main": [
        [
          {
            "node": "Merge 1 (DS+GPT)",
            "type": "main",
            "index": 1
          }
        ]
      ]
    },
    "Supabase: Gemini rounds INSERT": {
      "main": [
        [
          {
            "node": "Merge 2 (Gemini+Cohere)",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: Cohere rounds INSERT": {
      "main": [
        [
          {
            "node": "Merge 2 (Gemini+Cohere)",
            "type": "main",
            "index": 1
          }
        ]
      ]
    },
    "Merge 1 (DS+GPT)": {
      "main": [
        [
          {
            "node": "Merge 3 (Final)",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Merge 2 (Gemini+Cohere)": {
      "main": [
        [
          {
            "node": "Merge 3 (Final)",
            "type": "main",
            "index": 1
          }
        ]
      ]
    },
    "Merge 3 (Final)": {
      "main": [
        [
          {
            "node": "Code: Aggregate 결과",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code: Aggregate 결과": {
      "main": [
        [
          {
            "node": "AI Agent: GPT-4o 종합",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "AI Agent: GPT-4o 종합": {
      "main": [
        [
          {
            "node": "Supabase: ideas UPDATE (l3_ready)",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: ideas UPDATE (l3_ready)": {
      "main": [
        [
          {
            "node": "Supabase: idea_events INSERT",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "OpenAI Chat Model": {
      "ai_languageModel": [
        [
          {
            "node": "AI Agent: GPT-4o 종합",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: idea_events INSERT": {
      "main": [
        [
          {
            "node": "HTTP: OpenWebUI 결과 주입",
            "type": "main",
            "index": 0
          },
          {
            "node": "Telegram: L3 완료 알림",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "pinData": {},
  "meta": {
    "instanceId": "e3e9f3a229a737a6f2b02bdf4155d794026607f8b17ea67779b22aae422553f9"
  }
}

```

<br>

---
---

<br>

## WF4_버전저장_임베딩
```json
{
  "nodes": [
    {
      "parameters": {
        "inputSource": "passthrough"
      },
      "id": "wf4-01",
      "name": "Execute Workflow Trigger",
      "type": "n8n-nodes-base.executeWorkflowTrigger",
      "typeVersion": 1.1,
      "position": [
        0,
        304
      ]
    },
    {
      "parameters": {
        "operation": "getAll",
        "tableId": "ideas",
        "returnAll": true,
        "filters": {
          "conditions": [
            {
              "keyName": "id",
              "condition": "eq",
              "keyValue": "={{ $json.idea_id }}"
            }
          ]
        }
      },
      "id": "wf4-02",
      "name": "Supabase: ideas 조회",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        272,
        304
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "operation": "getAll",
        "tableId": "idea_contents",
        "returnAll": true,
        "filters": {
          "conditions": [
            {
              "keyName": "idea_id",
              "condition": "eq",
              "keyValue": "={{ $('Execute Workflow Trigger').first().json.idea_id }}"
            }
          ]
        }
      },
      "id": "wf4-03",
      "name": "Supabase: idea_contents 조회",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        528,
        304
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "jsCode": "const idea = $('Supabase: ideas 조회').first().json;\nconst contentsItems = $('Supabase: idea_contents 조회').all();\nconst contents = contentsItems.length > 0 ? contentsItems[0].json : {};\n\nconst snapshot = {\n  title: idea.title,\n  summary: idea.summary,\n  level: idea.level,\n  status: idea.status,\n  tags: idea.tags,\n  confidence: idea.confidence,\n  contents: {\n    problem: contents.problem || null,\n    target_user: contents.target_user || null,\n    core_value: contents.core_value || null,\n    solution: contents.solution || null,\n    differentiator: contents.differentiator || null,\n    risks: contents.risks || null,\n    open_questions: contents.open_questions || null,\n    next_actions: contents.next_actions || null\n  },\n  snapshot_at: new Date().toISOString()\n};\n\nconst rawEmbed = `${idea.title || ''}. ${idea.summary || ''}`.trim();\nconst embedInput = rawEmbed.length > 0 ? rawEmbed : (idea.title || 'unknown');\n\nreturn [{\n  json: {\n    idea_id: idea.id,\n    version_no: (idea.current_version || 1) + 1,\n    content_snapshot: snapshot,\n    embed_input: embedInput\n  }\n}];"
      },
      "id": "wf4-04",
      "name": "Code Node: 스냅샷 JSON 생성",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        784,
        304
      ]
    },
    {
      "parameters": {
        "tableId": "idea_versions",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "idea_id",
              "fieldValue": "={{ $json.idea_id }}"
            },
            {
              "fieldId": "version_no",
              "fieldValue": "={{ $json.version_no }}"
            },
            {
              "fieldId": "content_snapshot",
              "fieldValue": "={{ JSON.stringify($json.content_snapshot) }}"
            },
            {
              "fieldId": "change_reason",
              "fieldValue": "자동 스냅샷 (시스템)"
            },
            {
              "fieldId": "changed_by",
              "fieldValue": "system"
            },
            {
              "fieldId": "interface_used",
              "fieldValue": "system"
            }
          ]
        }
      },
      "id": "wf4-05",
      "name": "Supabase: idea_versions INSERT",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        1040,
        304
      ],
      "retryOnFail": true,
      "maxTries": 2,
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.cohere.ai/v1/embed",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Authorization",
              "value": "=Bearer {{ $env.COHERE_API_KEY }}"
            },
            {
              "name": "Content-Type",
              "value": "application/json"
            }
          ]
        },
        "sendBody": true,
        "contentType": "raw",
        "rawContentType": "application/json",
        "body": "={{ JSON.stringify({model: 'embed-multilingual-v3.0', texts: [$('Code Node: 스냅샷 JSON 생성').first().json.embed_input], input_type: 'search_document'}) }}",
        "options": {}
      },
      "id": "wf4-06",
      "name": "HTTP: Cohere 임베딩 생성",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [
        1312,
        304
      ],
      "retryOnFail": true,
      "maxTries": 3,
      "waitBetweenTries": 1000,
      "onError": "continueRegularOutput"
    },
    {
      "parameters": {
        "operation": "update",
        "tableId": "ideas",
        "filters": {
          "conditions": [
            {
              "keyName": "id",
              "condition": "eq",
              "keyValue": "={{ $('Code Node: 스냅샷 JSON 생성').first().json.idea_id }}"
            }
          ]
        },
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "embedding",
              "fieldValue": "={{ JSON.stringify($json.embeddings[0]) }}"
            },
            {
              "fieldId": "current_version",
              "fieldValue": "={{ $('Code Node: 스냅샷 JSON 생성').first().json.version_no }}"
            },
            {
              "fieldId": "updated_at",
              "fieldValue": "={{ new Date().toISOString() }}"
            }
          ]
        }
      },
      "id": "wf4-07",
      "name": "Supabase: ideas UPDATE (embedding)",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        1568,
        304
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    }
  ],
  "connections": {
    "Execute Workflow Trigger": {
      "main": [
        [
          {
            "node": "Supabase: ideas 조회",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: ideas 조회": {
      "main": [
        [
          {
            "node": "Supabase: idea_contents 조회",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: idea_contents 조회": {
      "main": [
        [
          {
            "node": "Code Node: 스냅샷 JSON 생성",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code Node: 스냅샷 JSON 생성": {
      "main": [
        [
          {
            "node": "Supabase: idea_versions INSERT",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: idea_versions INSERT": {
      "main": [
        [
          {
            "node": "HTTP: Cohere 임베딩 생성",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "HTTP: Cohere 임베딩 생성": {
      "main": [
        [
          {
            "node": "Supabase: ideas UPDATE (embedding)",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "pinData": {},
  "meta": {
    "instanceId": "e3e9f3a229a737a6f2b02bdf4155d794026607f8b17ea67779b22aae422553f9"
  }
}

```

<br>

---
---

<br>

## WF5_관계탐지
```json
{
  "nodes": [
    {
      "parameters": {
        "inputSource": "passthrough"
      },
      "id": "wf5-01",
      "name": "Execute Workflow Trigger",
      "type": "n8n-nodes-base.executeWorkflowTrigger",
      "typeVersion": 1.1,
      "position": [
        0,
        304
      ]
    },
    {
      "parameters": {
        "operation": "getAll",
        "tableId": "ideas",
        "returnAll": true,
        "filters": {
          "conditions": [
            {
              "keyName": "id",
              "condition": "eq",
              "keyValue": "={{ $json.idea_id }}"
            }
          ]
        }
      },
      "id": "wf5-02",
      "name": "Supabase: 신규 아이디어 조회",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        272,
        304
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "operation": "getAll",
        "tableId": "ideas",
        "filters": {
          "conditions": [
            {
              "keyName": "id",
              "condition": "neq",
              "keyValue": "={{ $('Execute Workflow Trigger').first().json.idea_id }}"
            },
            {
              "keyName": "status",
              "condition": "neq",
              "keyValue": "rejected"
            },
            {
              "keyName": "created_at",
              "condition": "gte",
              "keyValue": "={{ new Date(Date.now() - 90 * 24 * 60 * 60 * 1000).toISOString() }}"
            }
          ]
        }
      },
      "id": "wf5-03",
      "name": "Supabase: 기존 ideas 목록 조회",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        528,
        304
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "jsCode": "const newIdea = $('Supabase: 신규 아이디어 조회').first().json;\nconst existingItems = $input.all();\nconst existingIdeas = existingItems.map(i => i.json);\n\nreturn [{\n  json: {\n    idea_id: $('Execute Workflow Trigger').first().json.idea_id,\n    new_idea: newIdea,\n    existing_ideas: existingIdeas,\n    count: existingIdeas.length\n  }\n}];"
      },
      "id": "wf5-04",
      "name": "Code: 목록 집계",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        784,
        304
      ]
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 2
          },
          "conditions": [
            {
              "id": "cond-count",
              "leftValue": "={{ $json.count }}",
              "rightValue": 5,
              "operator": {
                "type": "number",
                "operation": "gte"
              }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      },
      "id": "wf5-05",
      "name": "IF: 5개 이상?",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.3,
      "position": [
        1040,
        304
      ]
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.deepseek.com/v1/chat/completions",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Authorization",
              "value": "=Bearer {{ $env.DEEPSEEK_API_KEY }}"
            },
            {
              "name": "Content-Type",
              "value": "application/json"
            }
          ]
        },
        "sendBody": true,
        "contentType": "raw",
        "rawContentType": "application/json",
        "body": "={{ JSON.stringify({ model: 'deepseek-chat', messages: [ { role: 'system', content: '당신은 아이디어 관계 분석 전문가입니다. 신규 아이디어와 기존 아이디어 목록을 비교하여 의미 있는 관계가 있으면 JSON으로 반환하세요.\\n\\n관계 유형:\\n- child_of: 기존 아이디어의 하위 개념\\n- extends: 기존 아이디어를 확장\\n- conflicts_with: 기존 아이디어와 충돌\\n- duplicate: 기존 아이디어와 중복\\n- depends_on: 기존 아이디어에 의존\\n\\n반환 형식: {\"relations\": [{\"to_idea_id\": \"uuid\", \"type\": \"extends\", \"reason\": \"관계 설명\"}]}\\n관계가 없으면: {\"relations\": []}' }, { role: 'user', content: '신규 아이디어:\\n제목: ' + $json.new_idea.title + '\\n요약: ' + ($json.new_idea.summary || '') + '\\n\\n기존 아이디어 목록:\\n' + $json.existing_ideas.slice(0,20).map(i => 'ID: ' + i.id + '\\n제목: ' + i.title + '\\n요약: ' + (i.summary || '')).join('\\n---\\n') } ], response_format: { type: 'json_object' }, max_tokens: 2000 }) }}",
        "options": {}
      },
      "id": "wf5-06",
      "name": "HTTP: DeepSeek 관계 탐지",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [
        1312,
        160
      ],
      "onError": "continueRegularOutput"
    },
    {
      "parameters": {
        "jsCode": "const content = $json.choices?.[0]?.message?.content || '{\"relations\": []}';\nlet parsed;\ntry {\n  parsed = JSON.parse(content);\n} catch(e) {\n  parsed = { relations: [] };\n}\nconst relations = Array.isArray(parsed.relations)\n  ? parsed.relations.filter(r => r.to_idea_id && r.type)\n  : [];\n\nconst idea_id = $('Execute Workflow Trigger').first().json.idea_id;\nconst newIdea = $('Supabase: 신규 아이디어 조회').first().json;\n\nreturn [{\n  json: {\n    idea_id: idea_id,\n    new_idea_title: newIdea.title,\n    relations: relations\n  }\n}];"
      },
      "id": "wf5-07",
      "name": "Code: relations 파싱",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        1568,
        160
      ]
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 2
          },
          "conditions": [
            {
              "id": "cond-relations",
              "leftValue": "={{ $json.relations.length }}",
              "rightValue": 0,
              "operator": {
                "type": "number",
                "operation": "gt"
              }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      },
      "id": "wf5-08",
      "name": "IF: relations 비어있지 않음?",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.3,
      "position": [
        1824,
        160
      ]
    },
    {
      "parameters": {
        "jsCode": "const idea_id = $json.idea_id;\nconst relations = $json.relations || [];\nif (relations.length === 0) return [];\nreturn relations.map(r => ({\n  json: {\n    from_idea_id: idea_id,\n    to_idea_id: r.to_idea_id,\n    relation_type: r.type,\n    note: r.reason || '',\n    created_by: 'system'\n  }\n}));"
      },
      "id": "wf5-09",
      "name": "Code: relations 배열 펼치기",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        2080,
        64
      ]
    },
    {
      "parameters": {
        "tableId": "idea_relations",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "from_idea_id",
              "fieldValue": "={{ $json.from_idea_id }}"
            },
            {
              "fieldId": "to_idea_id",
              "fieldValue": "={{ $json.to_idea_id }}"
            },
            {
              "fieldId": "relation_type",
              "fieldValue": "={{ $json.relation_type }}"
            },
            {
              "fieldId": "note",
              "fieldValue": "={{ $json.note }}"
            },
            {
              "fieldId": "created_by",
              "fieldValue": "system"
            }
          ]
        }
      },
      "id": "wf5-10",
      "name": "Supabase: idea_relations INSERT",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        2352,
        64
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      },
      "onError": "continueRegularOutput"
    },
    {
      "parameters": {
        "jsCode": "const idea_id = $('Execute Workflow Trigger').first().json.idea_id;\nconst newIdea = $('Supabase: 신규 아이디어 조회').first().json;\nconst relations = $('Code: relations 파싱').first().json.relations || [];\nconst domain = $env.DOMAIN || 'chat.your-domain.com';\n\nconst relationSummary = relations.map(r => `↔ ${r.to_idea_id} (${r.type})`).join('\\n');\n\nreturn [{\n  json: {\n    idea_id: idea_id,\n    new_idea_title: newIdea.title,\n    relations: relations,\n    relation_summary: relationSummary,\n    relations_count: relations.length,\n    webChatUrl: `https://chat.${domain}`\n  }\n}];"
      },
      "id": "wf5-11",
      "name": "Code: 요약 집계",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        2608,
        64
      ]
    },
    {
      "parameters": {
        "tableId": "idea_events",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "idea_id",
              "fieldValue": "={{ $json.idea_id }}"
            },
            {
              "fieldId": "event_type",
              "fieldValue": "relation_found"
            },
            {
              "fieldId": "actor",
              "fieldValue": "system"
            },
            {
              "fieldId": "interface",
              "fieldValue": "system"
            },
            {
              "fieldId": "detail",
              "fieldValue": "={{ JSON.stringify($json.relations) }}"
            }
          ]
        }
      },
      "id": "wf5-12",
      "name": "Supabase: idea_events INSERT",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        2864,
        64
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "chatId": {
          "__rl": true,
          "value": "={{ $env.TELEGRAM_CHAT_ID }}",
          "mode": "expression"
        },
        "text": "=🔗 관련 아이디어 발견!\n\n신규: {{ $json.new_idea_title }}\n관계:\n{{ $json.relation_summary }}\n\n자세히 보기: {{ $json.webChatUrl }}?mode=relations",
        "additionalFields": {}
      },
      "id": "wf5-13",
      "name": "Telegram: 관계 알림",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        3120,
        64
      ],
      "webhookId": "da2e30b0-5228-4d67-9a35-bb74c4483866",
      "credentials": {
        "telegramApi": {
          "id": "QPyTvrz94fuAYCBK",
          "name": "Telegram account"
        }
      }
    }
  ],
  "connections": {
    "Execute Workflow Trigger": {
      "main": [
        [
          {
            "node": "Supabase: 신규 아이디어 조회",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: 신규 아이디어 조회": {
      "main": [
        [
          {
            "node": "Supabase: 기존 ideas 목록 조회",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: 기존 ideas 목록 조회": {
      "main": [
        [
          {
            "node": "Code: 목록 집계",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code: 목록 집계": {
      "main": [
        [
          {
            "node": "IF: 5개 이상?",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "IF: 5개 이상?": {
      "main": [
        [
          {
            "node": "HTTP: DeepSeek 관계 탐지",
            "type": "main",
            "index": 0
          }
        ],
        []
      ]
    },
    "HTTP: DeepSeek 관계 탐지": {
      "main": [
        [
          {
            "node": "Code: relations 파싱",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code: relations 파싱": {
      "main": [
        [
          {
            "node": "IF: relations 비어있지 않음?",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "IF: relations 비어있지 않음?": {
      "main": [
        [
          {
            "node": "Code: relations 배열 펼치기",
            "type": "main",
            "index": 0
          }
        ],
        []
      ]
    },
    "Code: relations 배열 펼치기": {
      "main": [
        [
          {
            "node": "Supabase: idea_relations INSERT",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: idea_relations INSERT": {
      "main": [
        [
          {
            "node": "Code: 요약 집계",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code: 요약 집계": {
      "main": [
        [
          {
            "node": "Supabase: idea_events INSERT",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: idea_events INSERT": {
      "main": [
        [
          {
            "node": "Telegram: 관계 알림",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "pinData": {},
  "meta": {
    "instanceId": "e3e9f3a229a737a6f2b02bdf4155d794026607f8b17ea67779b22aae422553f9"
  }
}

```

<br>

---
---

<br>

## WF6_브리프생성
```json
{
  "nodes": [
    {
      "parameters": {
        "updates": [
          "message"
        ],
        "additionalFields": {}
      },
      "id": "wf6-01",
      "name": "Telegram Trigger",
      "type": "n8n-nodes-base.telegramTrigger",
      "typeVersion": 1.1,
      "position": [
        0,
        304
      ],
      "webhookId": "ee7b063b-3860-4fdc-ac45-5c3ab35ab70d",
      "credentials": {
        "telegramApi": {
          "id": "QPyTvrz94fuAYCBK",
          "name": "Telegram account"
        }
      }
    },
    {
      "parameters": {
        "jsCode": "const text = $json.message?.text || '';\nconst input = text.replace(/^브리프:\\s*/u, '').trim();\nconst uuidRegex = /^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;\nconst chat_id = $json.message?.chat?.id;\n\nreturn [{\n  json: {\n    input_type: uuidRegex.test(input) ? 'uuid' : 'keyword',\n    query: input,\n    chat_id: chat_id\n  }\n}];"
      },
      "id": "wf6-02",
      "name": "Code: UUID/키워드 판단",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        272,
        304
      ]
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 2
          },
          "conditions": [
            {
              "id": "cond-uuid",
              "leftValue": "={{ $json.input_type }}",
              "rightValue": "uuid",
              "operator": {
                "type": "string",
                "operation": "equals"
              }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      },
      "id": "wf6-03",
      "name": "IF: UUID?",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.3,
      "position": [
        528,
        304
      ]
    },
    {
      "parameters": {
        "operation": "getAll",
        "tableId": "ideas",
        "returnAll": true,
        "filters": {
          "conditions": [
            {
              "keyName": "id",
              "condition": "eq",
              "keyValue": "={{ $json.query }}"
            }
          ]
        }
      },
      "id": "wf6-04a1",
      "name": "Supabase: ideas 조회",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        784,
        112
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "operation": "getAll",
        "tableId": "idea_contents",
        "returnAll": true,
        "filters": {
          "conditions": [
            {
              "keyName": "idea_id",
              "condition": "eq",
              "keyValue": "={{ $('Code: UUID/키워드 판단').first().json.query }}"
            }
          ]
        }
      },
      "id": "wf6-04a2",
      "name": "Supabase: idea_contents 조회",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        1040,
        112
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    },
    {
      "parameters": {
        "jsCode": "const idea = $('Supabase: ideas 조회').first()?.json || {};\nconst contents = $('Supabase: idea_contents 조회').all()[0]?.json || {};\nconst { query, chat_id } = $('Code: UUID/키워드 판단').first().json;\nconst domain = $env.DOMAIN || 'chat.your-domain.com';\n\nif (!idea.id) return [{ json: { error: '아이디어를 찾을 수 없습니다.', chat_id, query_type: 'uuid', query, idea_id: '', webChatUrl: '' } }];\n\nreturn [{\n  json: {\n    idea_id: idea.id,\n    chat_id,\n    query_type: 'uuid',\n    query,\n    webChatUrl: `https://chat.${domain}/?idea_id=${idea.id}`,\n    idea_data: JSON.stringify({\n      title: idea.title, summary: idea.summary,\n      level: idea.level, status: idea.status, tags: idea.tags,\n      problem: contents.problem, target_user: contents.target_user,\n      core_value: contents.core_value, solution: contents.solution,\n      differentiator: contents.differentiator, risks: contents.risks,\n      open_questions: contents.open_questions, next_actions: contents.next_actions\n    }, null, 2)\n  }\n}];"
      },
      "id": "wf6-04a3",
      "name": "Code: UUID 데이터 정규화",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        1312,
        112
      ]
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.cohere.ai/v1/embed",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Authorization",
              "value": "=Bearer {{ $env.COHERE_API_KEY }}"
            },
            {
              "name": "Content-Type",
              "value": "application/json"
            }
          ]
        },
        "sendBody": true,
        "contentType": "raw",
        "rawContentType": "application/json",
        "body": "={{ JSON.stringify({model: 'embed-multilingual-v3.0', texts: [$('Code: UUID/키워드 판단').first().json.query], input_type: 'search_query'}) }}",
        "options": {}
      },
      "id": "wf6-04b1",
      "name": "HTTP: Cohere 키워드 임베딩",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [
        784,
        512
      ]
    },
    {
      "parameters": {
        "method": "POST",
        "url": "={{ $env.SUPABASE_URL }}/rest/v1/rpc/search_ideas_semantic",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "apikey",
              "value": "={{ $env.SUPABASE_KEY }}"
            },
            {
              "name": "Authorization",
              "value": "=Bearer {{ $env.SUPABASE_KEY }}"
            },
            {
              "name": "Content-Type",
              "value": "application/json"
            }
          ]
        },
        "sendBody": true,
        "contentType": "raw",
        "rawContentType": "application/json",
        "body": "={{ JSON.stringify({query_embedding: $json.embeddings[0], match_count: 3}) }}",
        "options": {}
      },
      "id": "wf6-04b2",
      "name": "HTTP: Supabase RPC 시맨틱 검색",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [
        1040,
        512
      ]
    },
    {
      "parameters": {
        "jsCode": "const ideas = Array.isArray($json) ? $json : [$json];\nconst { query, chat_id } = $('Code: UUID/키워드 판단').first().json;\nconst domain = $env.DOMAIN || 'chat.your-domain.com';\nconst firstIdea = ideas[0] || {};\n\nreturn [{\n  json: {\n    idea_id: firstIdea.id || '',\n    chat_id,\n    query_type: 'keyword',\n    query,\n    webChatUrl: firstIdea.id ? `https://chat.${domain}/?idea_id=${firstIdea.id}` : `https://chat.${domain}`,\n    idea_data: JSON.stringify(ideas.map(i => ({\n      title: i.title, summary: i.summary,\n      level: i.level, status: i.status,\n      tags: i.tags, similarity: i.similarity\n    })), null, 2)\n  }\n}];"
      },
      "id": "wf6-04b3",
      "name": "Code: 키워드 데이터 정규화",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        1312,
        512
      ]
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.openai.com/v1/chat/completions",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Authorization",
              "value": "=Bearer {{ $env.OPENAI_API_KEY }}"
            },
            {
              "name": "Content-Type",
              "value": "application/json"
            }
          ]
        },
        "sendBody": true,
        "contentType": "raw",
        "rawContentType": "application/json",
        "body": "={{ JSON.stringify({model: 'gpt-4o-mini', messages: [{role: 'system', content: '당신은 아이디어 분석 전문가입니다. 주어진 데이터를 기반으로 Telegram 메시지용 간결한 브리프를 마크다운 형식으로 작성하세요. 한국어로 응답하세요.'}, {role: 'user', content: '다음 아이디어 데이터를 기반으로 브리프를 작성하세요:\n\n' + $json.idea_data + '\n\n다음 구조로 작성하세요:\n## 핵심 요약\n## 현재 상태\n## 미해결 질문\n## AI 검토 요점\n## 다음 권장 액션'}], max_tokens: 1000}) }}",
        "options": {}
      },
      "id": "wf6-05",
      "name": "HTTP: GPT-4o-mini 브리프 생성",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [
        1568,
        304
      ],
      "onError": "continueRegularOutput"
    },
    {
      "parameters": {
        "jsCode": "const briefText = $json.choices?.[0]?.message?.content || '브리프를 생성할 수 없습니다.';\n\nlet branchData = {};\ntry {\n  const uuidItems = $('Code: UUID 데이터 정규화').all();\n  if (uuidItems.length > 0) branchData = uuidItems[0].json;\n} catch(e) {}\n\nif (!branchData.chat_id) {\n  try {\n    const kwItems = $('Code: 키워드 데이터 정규화').all();\n    if (kwItems.length > 0) branchData = kwItems[0].json;\n  } catch(e) {}\n}\n\nreturn [{\n  json: {\n    idea_id: branchData.idea_id || '',\n    chat_id: branchData.chat_id || '',\n    query_type: branchData.query_type || '',\n    query: branchData.query || '',\n    webChatUrl: branchData.webChatUrl || '',\n    brief_text: briefText\n  }\n}];"
      },
      "id": "wf6-06",
      "name": "Code: 브리프 응답 추출",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        1824,
        304
      ]
    },
    {
      "parameters": {
        "chatId": {
          "__rl": true,
          "value": "={{ $json.chat_id }}",
          "mode": "expression"
        },
        "text": "=📋 아이디어 브리프\n\n{{ $json.brief_text }}",
        "additionalFields": {
          "parse_mode": "Markdown"
        }
      },
      "id": "wf6-07",
      "name": "Telegram: 브리프 전송",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        2080,
        304
      ],
      "webhookId": "93dd90c0-2b42-490c-9018-6cc936e131bd",
      "credentials": {
        "telegramApi": {
          "id": "QPyTvrz94fuAYCBK",
          "name": "Telegram account"
        }
      }
    },
    {
      "parameters": {
        "chatId": {
          "__rl": true,
          "value": "={{ $json.chat_id }}",
          "mode": "expression"
        },
        "text": "=🖥️ 더 상세히 보기:\n{{ $json.webChatUrl }}?mode=brief\n\n💬 AI와 이어서 대화하기:\n{{ $json.webChatUrl }}?mode=expand",
        "additionalFields": {}
      },
      "id": "wf6-08",
      "name": "Telegram: Open WebUI 딥링크",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        2352,
        304
      ],
      "webhookId": "d67dadc5-c668-4641-b424-1f847155557f",
      "credentials": {
        "telegramApi": {
          "id": "QPyTvrz94fuAYCBK",
          "name": "Telegram account"
        }
      }
    },
    {
      "parameters": {
        "tableId": "idea_events",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "idea_id",
              "fieldValue": "={{ $json.idea_id }}"
            },
            {
              "fieldId": "event_type",
              "fieldValue": "brief_generated"
            },
            {
              "fieldId": "actor",
              "fieldValue": "user"
            },
            {
              "fieldId": "interface",
              "fieldValue": "telegram"
            },
            {
              "fieldId": "detail",
              "fieldValue": "={{ JSON.stringify({query_type: $json.query_type, query: $json.query}) }}"
            }
          ]
        }
      },
      "id": "wf6-09",
      "name": "Supabase: idea_events INSERT",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        2608,
        304
      ],
      "credentials": {
        "supabaseApi": {
          "id": "tRsIjBjf18MyDG33",
          "name": "Supabase account"
        }
      }
    }
  ],
  "connections": {
    "Telegram Trigger": {
      "main": [
        [
          {
            "node": "Code: UUID/키워드 판단",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code: UUID/키워드 판단": {
      "main": [
        [
          {
            "node": "IF: UUID?",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "IF: UUID?": {
      "main": [
        [
          {
            "node": "Supabase: ideas 조회",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "HTTP: Cohere 키워드 임베딩",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: ideas 조회": {
      "main": [
        [
          {
            "node": "Supabase: idea_contents 조회",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase: idea_contents 조회": {
      "main": [
        [
          {
            "node": "Code: UUID 데이터 정규화",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code: UUID 데이터 정규화": {
      "main": [
        [
          {
            "node": "HTTP: GPT-4o-mini 브리프 생성",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "HTTP: Cohere 키워드 임베딩": {
      "main": [
        [
          {
            "node": "HTTP: Supabase RPC 시맨틱 검색",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "HTTP: Supabase RPC 시맨틱 검색": {
      "main": [
        [
          {
            "node": "Code: 키워드 데이터 정규화",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code: 키워드 데이터 정규화": {
      "main": [
        [
          {
            "node": "HTTP: GPT-4o-mini 브리프 생성",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "HTTP: GPT-4o-mini 브리프 생성": {
      "main": [
        [
          {
            "node": "Code: 브리프 응답 추출",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code: 브리프 응답 추출": {
      "main": [
        [
          {
            "node": "Telegram: 브리프 전송",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Telegram: 브리프 전송": {
      "main": [
        [
          {
            "node": "Telegram: Open WebUI 딥링크",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Telegram: Open WebUI 딥링크": {
      "main": [
        [
          {
            "node": "Supabase: idea_events INSERT",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "pinData": {},
  "meta": {
    "instanceId": "e3e9f3a229a737a6f2b02bdf4155d794026607f8b17ea67779b22aae422553f9"
  }
}

```

<br>

---
---

<br>

## WF7_OpenLoop
```json
{
  "nodes": [
    {
      "parameters": {
        "updates": [
          "message"
        ],
        "additionalFields": {}
      },
      "id": "wf7-node-1",
      "name": "Telegram Trigger",
      "type": "n8n-nodes-base.telegramTrigger",
      "typeVersion": 1.2,
      "position": [
        240,
        304
      ],
      "webhookId": "b6909957-1ab9-4426-999d-81800c8bf3e9",
      "credentials": {}
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "version": 2,
            "leftValue": "",
            "caseSensitive": true,
            "typeValidation": "strict"
          },
          "conditions": [
            {
              "id": "cond-openloop-1",
              "leftValue": "={{ $json.message.text }}",
              "rightValue": "열린고리",
              "operator": {
                "type": "string",
                "operation": "equals",
                "name": "filter.operator.equals"
              }
            }
          ],
          "combinator": "and"
        },
        "options": {
          "ignoreCase": false
        }
      },
      "id": "wf7-node-2",
      "name": "열린고리 확인",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.3,
      "position": [
        464,
        304
      ]
    },
    {
      "parameters": {
        "operation": "executeQuery",
        "query": "SELECT\n  id,\n  title,\n  level,\n  status,\n  confidence,\n  created_at,\n  updated_at,\n  EXTRACT(DAY FROM NOW() - updated_at)::int AS stale_days\nFROM ideas\nWHERE status NOT IN ('finalized', 'on_hold', 'rejected')\nORDER BY\n  CASE level WHEN 'L3' THEN 1 WHEN 'L2' THEN 2 ELSE 3 END,\n  updated_at ASC\nLIMIT 20",
        "options": {}
      },
      "id": "wf7-node-3",
      "name": "미완료 아이디어 조회",
      "type": "n8n-nodes-base.postgres",
      "typeVersion": 2.6,
      "position": [
        688,
        304
      ],
      "credentials": {},
      "onError": "continueRegularOutput"
    },
    {
      "parameters": {
        "jsCode": "const ideas = $input.all().map(item => {\n  const idea = item.json;\n  const staleDays = idea.stale_days || 0;\n  const confidence = idea.confidence || 1;\n  const levelBonus = idea.level === 'L3' ? 20\n                   : idea.level === 'L2' ? 10\n                   : 0;\n  const urgencyScore = (staleDays * 0.5) + (confidence * 5) + levelBonus;\n  return {\n    json: {\n      ...idea,\n      urgency_score: Math.round(urgencyScore),\n      urgency_label: urgencyScore >= 30 ? '🔴'\n                   : urgencyScore >= 15 ? '🟡'\n                   : '⚪'\n    }\n  };\n});\nreturn ideas.sort((a, b) => b.json.urgency_score - a.json.urgency_score);"
      },
      "id": "wf7-node-4",
      "name": "긴급도 점수 계산",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        912,
        304
      ]
    },
    {
      "parameters": {
        "jsCode": "const ideas = $input.all().map(i => i.json);\nconst total = ideas.length;\nconst chatId = $('Telegram Trigger').first().json.message.chat.id;\n\nif (total === 0) {\n  return [{\n    json: {\n      message: '✅ 열린 고리가 없습니다. 모든 아이디어가 처리되었습니다!',\n      chat_id: chatId\n    }\n  }];\n}\n\nconst l3 = ideas.filter(i => i.level === 'L3');\nconst l2 = ideas.filter(i => i.level === 'L2');\nconst l1 = ideas.filter(i => i.level === 'L1');\nconst top3 = ideas.slice(0, 3);\n\nlet msg = `🔓 열린 고리 (${total}개)\\n\\n`;\n\nif (l3.length > 0) {\n  msg += `🔴 L3 고도화 단계:\\n`;\n  l3.forEach(i => {\n    msg += `  ${i.urgency_label} ${i.title} — ${i.stale_days}일째 대기\\n`;\n  });\n  msg += '\\n';\n}\n\nif (l2.length > 0) {\n  msg += `🟡 L2 확장 단계:\\n`;\n  l2.forEach(i => {\n    msg += `  ${i.urgency_label} ${i.title} — ${i.stale_days}일째 대기\\n`;\n  });\n  msg += '\\n';\n}\n\nif (l1.length > 0) {\n  msg += `⚪ L1 수집 단계:\\n`;\n  l1.forEach(i => {\n    msg += `  ${i.urgency_label} ${i.title} — ${i.stale_days}일째 대기\\n`;\n  });\n  msg += '\\n';\n}\n\nmsg += `⚡ 가장 긴급한 항목:\\n`;\ntop3.forEach((i, idx) => {\n  msg += `${idx + 1}. ${i.title} (점수: ${i.urgency_score})\\n`;\n});\n\nreturn [{\n  json: {\n    message: msg,\n    chat_id: chatId\n  }\n}];"
      },
      "id": "wf7-node-5",
      "name": "메시지 포맷팅",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        1120,
        304
      ]
    },
    {
      "parameters": {
        "chatId": "={{ $json.chat_id }}",
        "text": "={{ $json.message }}",
        "additionalFields": {}
      },
      "id": "wf7-node-6",
      "name": "열린 고리 현황 전송",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        1344,
        304
      ],
      "webhookId": "6b931ca7-a316-42be-abf8-dadb8d5f530c",
      "credentials": {}
    }
  ],
  "connections": {
    "Telegram Trigger": {
      "main": [
        [
          {
            "node": "열린고리 확인",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "열린고리 확인": {
      "main": [
        [
          {
            "node": "미완료 아이디어 조회",
            "type": "main",
            "index": 0
          }
        ],
        []
      ]
    },
    "미완료 아이디어 조회": {
      "main": [
        [
          {
            "node": "긴급도 점수 계산",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "긴급도 점수 계산": {
      "main": [
        [
          {
            "node": "메시지 포맷팅",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "메시지 포맷팅": {
      "main": [
        [
          {
            "node": "열린 고리 현황 전송",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "pinData": {},
  "meta": {
    "instanceId": "e3e9f3a229a737a6f2b02bdf4155d794026607f8b17ea67779b22aae422553f9"
  }
}

```

<br>

---
---

<br>

## WF8_PassiveIntake
```json

{
  "nodes": [
    {
      "parameters": {
        "updates": [
          "message"
        ],
        "additionalFields": {}
      },
      "id": "w8-a1",
      "name": "Telegram Trigger",
      "type": "n8n-nodes-base.telegramTrigger",
      "typeVersion": 1.2,
      "position": [
        240,
        208
      ],
      "webhookId": "b4ae1dd6-9901-4ce7-948a-967471762237",
      "credentials": {}
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "version": 2,
            "leftValue": "",
            "caseSensitive": true,
            "typeValidation": "loose"
          },
          "conditions": [
            {
              "id": "a2-c1",
              "leftValue": "={{ $json.message.text }}",
              "rightValue": "(💡|인사이트:)",
              "operator": {
                "type": "string",
                "operation": "regex",
                "name": "filter.operator.regex"
              }
            },
            {
              "id": "a2-c2",
              "leftValue": "={{ ($json.message.text || '').length }}",
              "rightValue": 20,
              "operator": {
                "type": "number",
                "operation": "gt",
                "name": "filter.operator.gt"
              }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      },
      "id": "w8-a2",
      "name": "A: 필터 조건 확인",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.3,
      "position": [
        464,
        208
      ]
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "={{ $json.message.text }}",
        "options": {
          "systemMessage": "다음 메시지에서 제품/서비스/비즈니스 아이디어를 추출하세요.\n아이디어가 있으면 JSON으로, 없으면 null을 반환하세요.\n\n반환 형식:\n{\"idea\": {\"title\": \"아이디어 제목 (20자 이내)\", \"summary\": \"한 줄 요약\", \"tags\": [\"태그1\", \"태그2\"], \"confidence\": 3}, \"source\": \"원본 메시지 출체 설명\"}\n\n아이디어가 없으면 null을 반환하세요."
        }
      },
      "id": "w8-a3",
      "name": "A: 아이디어 후보 추출",
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3.1,
      "position": [
        704,
        208
      ]
    },
    {
      "parameters": {
        "options": {}
      },
      "id": "w8-a4",
      "name": "A: DeepSeek 모델",
      "type": "@n8n/n8n-nodes-langchain.lmChatDeepSeek",
      "typeVersion": 1,
      "position": [
        704,
        432
      ],
      "credentials": {}
    },
    {
      "parameters": {
        "jsCode": "const output = $json.output || '';\nlet result = { idea: null, source: null };\ntry {\n  const cleaned = output.replace(/```json\\n?/g, '').replace(/```\\n?/g, '').trim();\n  if (cleaned && cleaned.toLowerCase() !== 'null') {\n    const parsed = JSON.parse(cleaned);\n    if (parsed && parsed.idea) {\n      result = parsed;\n    }\n  }\n} catch(e) {}\nreturn [{ json: result }];"
      },
      "id": "w8-a5",
      "name": "A: JSON 파싱",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        960,
        208
      ]
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "version": 2,
            "leftValue": "",
            "caseSensitive": true,
            "typeValidation": "loose"
          },
          "conditions": [
            {
              "id": "a6-c1",
              "leftValue": "={{ !!$json.idea }}",
              "rightValue": true,
              "operator": {
                "type": "boolean",
                "operation": "equals",
                "name": "filter.operator.equals"
              }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      },
      "id": "w8-a6",
      "name": "A: 아이디어 존재 확인",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.3,
      "position": [
        1184,
        208
      ]
    },
    {
      "parameters": {
        "tableId": "ideas",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "title",
              "fieldValue": "={{ $json.idea.title }}"
            },
            {
              "fieldId": "summary",
              "fieldValue": "={{ $json.idea.summary }}"
            },
            {
              "fieldId": "confidence",
              "fieldValue": "={{ $json.idea.confidence }}"
            },
            {
              "fieldId": "level",
              "fieldValue": "L1"
            },
            {
              "fieldId": "status",
              "fieldValue": "inbox"
            },
            {
              "fieldId": "source_channel",
              "fieldValue": "agent_output"
            },
            {
              "fieldId": "source_message_ref",
              "fieldValue": "={{ String($('Telegram Trigger').first().json.message.message_id) }}"
            }
          ]
        }
      },
      "id": "w8-a7",
      "name": "A: ideas 저장",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        1408,
        208
      ],
      "credentials": {}
    },
    {
      "parameters": {
        "tableId": "idea_events",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "idea_id",
              "fieldValue": "={{ $json.id }}"
            },
            {
              "fieldId": "event_type",
              "fieldValue": "auto_captured"
            },
            {
              "fieldId": "to_status",
              "fieldValue": "inbox"
            },
            {
              "fieldId": "actor",
              "fieldValue": "passive_intake"
            },
            {
              "fieldId": "interface",
              "fieldValue": "telegram"
            },
            {
              "fieldId": "detail",
              "fieldValue": "={{ JSON.stringify({source: 'agent_output', original_text: $('Telegram Trigger').first().json.message.text}) }}"
            }
          ]
        }
      },
      "id": "w8-a8",
      "name": "A: idea_events 저장",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        1632,
        208
      ],
      "credentials": {}
    },
    {
      "parameters": {
        "chatId": "={{ $('Telegram Trigger').first().json.message.chat.id }}",
        "text": "={{ '💡 아이디어 자동 캐포!\\n\\n📌 ' + $('A: ideas 저장').first().json.title + '\\n📝 ' + $('A: ideas 저장').first().json.summary + '\\n\\n무시하기: 무시: ' + $('A: ideas 저장').first().json.id }}",
        "additionalFields": {}
      },
      "id": "w8-a9",
      "name": "A: 칡처 알림 전송",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        1840,
        208
      ],
      "webhookId": "ca03f2c3-29e2-45a2-a4c5-893d5db315e7",
      "credentials": {}
    },
    {
      "parameters": {
        "pollTimes": {
          "item": [
            {
              "mode": "everyMinute"
            }
          ]
        },
        "filters": {
          "readStatus": "unread"
        }
      },
      "id": "w8-b1",
      "name": "Gmail Trigger",
      "type": "n8n-nodes-base.gmailTrigger",
      "typeVersion": 1.3,
      "position": [
        240,
        688
      ],
      "credentials": {}
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "version": 2,
            "leftValue": "",
            "caseSensitive": false,
            "typeValidation": "loose"
          },
          "conditions": [
            {
              "id": "b2-c1",
              "leftValue": "={{ ($json.subject || '') + ' ' + ($json.snippet || '') }}",
              "rightValue": "(아이디어|서비스|제품|비즈니스|idea|product|service|startup)",
              "operator": {
                "type": "string",
                "operation": "regex",
                "name": "filter.operator.regex"
              }
            }
          ],
          "combinator": "and"
        },
        "options": {
          "ignoreCase": true
        }
      },
      "id": "w8-b2",
      "name": "B: 필터 조건 확인",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.3,
      "position": [
        464,
        688
      ]
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "={{ '제목: ' + $json.subject + '\\n\\n내용 미리보기: ' + $json.snippet }}",
        "options": {
          "systemMessage": "다음 이메일에서 제품/서비스/비즈니스 아이디어를 추출하세요.\n아이디어가 있으면 JSON으로, 없으면 null을 반환하세요.\n\n반환 형식:\n{\"idea\": {\"title\": \"아이디어 제목 (20자 이내)\", \"summary\": \"한 줄 요약\", \"tags\": [\"태그1\", \"태그2\"], \"confidence\": 3}, \"source\": \"발신자 및 이메일 제목\"}\n\n아이디어가 없으면 null을 반환하세요."
        }
      },
      "id": "w8-b3",
      "name": "B: 아이디어 후보 추출",
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3.1,
      "position": [
        704,
        688
      ]
    },
    {
      "parameters": {
        "options": {}
      },
      "id": "w8-b4",
      "name": "B: DeepSeek 모델",
      "type": "@n8n/n8n-nodes-langchain.lmChatDeepSeek",
      "typeVersion": 1,
      "position": [
        704,
        912
      ],
      "credentials": {}
    },
    {
      "parameters": {
        "jsCode": "const output = $json.output || '';\nlet result = { idea: null, source: null };\ntry {\n  const cleaned = output.replace(/```json\\n?/g, '').replace(/```\\n?/g, '').trim();\n  if (cleaned && cleaned.toLowerCase() !== 'null') {\n    const parsed = JSON.parse(cleaned);\n    if (parsed && parsed.idea) {\n      result = parsed;\n    }\n  }\n} catch(e) {}\nreturn [{ json: result }];"
      },
      "id": "w8-b5",
      "name": "B: JSON 파싱",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        960,
        688
      ]
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "version": 2,
            "leftValue": "",
            "caseSensitive": true,
            "typeValidation": "loose"
          },
          "conditions": [
            {
              "id": "b6-c1",
              "leftValue": "={{ !!$json.idea }}",
              "rightValue": true,
              "operator": {
                "type": "boolean",
                "operation": "equals",
                "name": "filter.operator.equals"
              }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      },
      "id": "w8-b6",
      "name": "B: 아이디어 존재 확인",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.3,
      "position": [
        1184,
        688
      ]
    },
    {
      "parameters": {
        "tableId": "ideas",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "title",
              "fieldValue": "={{ $json.idea.title }}"
            },
            {
              "fieldId": "summary",
              "fieldValue": "={{ $json.idea.summary }}"
            },
            {
              "fieldId": "confidence",
              "fieldValue": "={{ $json.idea.confidence }}"
            },
            {
              "fieldId": "level",
              "fieldValue": "L1"
            },
            {
              "fieldId": "status",
              "fieldValue": "inbox"
            },
            {
              "fieldId": "source_channel",
              "fieldValue": "gmail"
            },
            {
              "fieldId": "source_message_ref",
              "fieldValue": "={{ $('Gmail Trigger').first().json.id }}"
            }
          ]
        }
      },
      "id": "w8-b7",
      "name": "B: ideas 저장",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        1408,
        688
      ],
      "credentials": {}
    },
    {
      "parameters": {
        "tableId": "idea_events",
        "fieldsUi": {
          "fieldValues": [
            {
              "fieldId": "idea_id",
              "fieldValue": "={{ $json.id }}"
            },
            {
              "fieldId": "event_type",
              "fieldValue": "auto_captured"
            },
            {
              "fieldId": "to_status",
              "fieldValue": "inbox"
            },
            {
              "fieldId": "actor",
              "fieldValue": "passive_intake"
            },
            {
              "fieldId": "interface",
              "fieldValue": "email"
            },
            {
              "fieldId": "detail",
              "fieldValue": "={{ JSON.stringify({source: 'gmail', original_text: $('Gmail Trigger').first().json.subject + ': ' + $('Gmail Trigger').first().json.snippet}) }}"
            }
          ]
        }
      },
      "id": "w8-b8",
      "name": "B: idea_events 저장",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        1632,
        688
      ],
      "credentials": {}
    },
    {
      "parameters": {
        "chatId": "={{ $env.TELEGRAM_ADMIN_CHAT_ID }}",
        "text": "={{ '📧 이메일에서 아이디어 캐포!\\n발신: ' + $('Gmail Trigger').first().json.from + '\\n\\n📌 ' + $('B: ideas 저장').first().json.title + '\\n📝 ' + $('B: ideas 저장').first().json.summary + '\\n\\n무시하기: 무시: ' + $('B: ideas 저장').first().json.id }}",
        "additionalFields": {}
      },
      "id": "w8-b9",
      "name": "B: 칡처 알림 전송",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        1840,
        688
      ],
      "webhookId": "1a13bc23-45c9-4559-b8c1-5f5416e29111",
      "credentials": {}
    }
  ],
  "connections": {
    "Telegram Trigger": {
      "main": [
        [
          {
            "node": "A: 필터 조건 확인",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "A: 필터 조건 확인": {
      "main": [
        [
          {
            "node": "A: 아이디어 후보 추출",
            "type": "main",
            "index": 0
          }
        ],
        []
      ]
    },
    "A: 아이디어 후보 추출": {
      "main": [
        [
          {
            "node": "A: JSON 파싱",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "A: DeepSeek 모델": {
      "ai_languageModel": [
        [
          {
            "node": "A: 아이디어 후보 추출",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "A: JSON 파싱": {
      "main": [
        [
          {
            "node": "A: 아이디어 존재 확인",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "A: 아이디어 존재 확인": {
      "main": [
        [
          {
            "node": "A: ideas 저장",
            "type": "main",
            "index": 0
          }
        ],
        []
      ]
    },
    "A: ideas 저장": {
      "main": [
        [
          {
            "node": "A: idea_events 저장",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "A: idea_events 저장": {
      "main": [
        [
          {
            "node": "A: 칡처 알림 전송",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Gmail Trigger": {
      "main": [
        [
          {
            "node": "B: 필터 조건 확인",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "B: 필터 조건 확인": {
      "main": [
        [
          {
            "node": "B: 아이디어 후보 추출",
            "type": "main",
            "index": 0
          }
        ],
        []
      ]
    },
    "B: 아이디어 후보 추출": {
      "main": [
        [
          {
            "node": "B: JSON 파싱",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "B: DeepSeek 모델": {
      "ai_languageModel": [
        [
          {
            "node": "B: 아이디어 후보 추출",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "B: JSON 파싱": {
      "main": [
        [
          {
            "node": "B: 아이디어 존재 확인",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "B: 아이디어 존재 확인": {
      "main": [
        [
          {
            "node": "B: ideas 저장",
            "type": "main",
            "index": 0
          }
        ],
        []
      ]
    },
    "B: ideas 저장": {
      "main": [
        [
          {
            "node": "B: idea_events 저장",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "B: idea_events 저장": {
      "main": [
        [
          {
            "node": "B: 칡처 알림 전송",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "pinData": {},
  "meta": {
    "instanceId": "e3e9f3a229a737a6f2b02bdf4155d794026607f8b17ea67779b22aae422553f9"
  }
}


```

<br>

---
---

<br>

## WF9_DreamCycle
```json

{
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "field": "weeks",
              "triggerAtDay": [
                1
              ],
              "triggerAtHour": 8
            }
          ]
        }
      },
      "id": "node_schedule",
      "name": "Schedule Trigger",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.3,
      "position": [
        0,
        1312
      ]
    },
    {
      "parameters": {
        "operation": "executeQuery",
        "query": "SELECT id, title, status, confidence, created_at, EXTRACT(DAY FROM NOW() - created_at)::int AS days_in_inbox FROM ideas WHERE status = 'inbox' AND created_at < NOW() - INTERVAL '7 days' ORDER BY created_at ASC",
        "options": {}
      },
      "id": "node_bq1_query",
      "name": "BQ1: inbox 방치 조회",
      "type": "n8n-nodes-base.postgres",
      "typeVersion": 2.6,
      "position": [
        304,
        0
      ]
    },
    {
      "parameters": {
        "jsCode": "const items = $input.all().map(i => i.json);\nif (items.length === 0) return [];\nconst list = items.slice(0, 10).map(i => `${i.title} — ${i.days_in_inbox}일째`).join('\\n');\nconst msg = `⏰ inbox 7일 이상 방치 (${items.length}개)\\n\\n${list}\\n\\n👉 확장하거나 보류 처리하세요.`;\nreturn [{json: {message: msg}}];"
      },
      "id": "node_bq1_format",
      "name": "BQ1: 알림 포맷팅",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        608,
        0
      ]
    },
    {
      "parameters": {
        "chatId": "={{ $env.TELEGRAM_ADMIN_CHAT_ID }}",
        "text": "={{ $json.message }}",
        "additionalFields": {}
      },
      "id": "node_bq1_telegram",
      "name": "BQ1: Telegram 알림",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        912,
        0
      ],
      "webhookId": "9625c980-6068-4e07-ba5b-2e833d8f0e98"
    },
    {
      "parameters": {
        "operation": "executeQuery",
        "query": "SELECT id, title, status, level, updated_at, EXTRACT(DAY FROM NOW() - updated_at)::int AS days_stale FROM ideas WHERE status = 'organized' AND level = 'L1' AND updated_at < NOW() - INTERVAL '14 days' ORDER BY updated_at ASC",
        "options": {}
      },
      "id": "node_bq2_query",
      "name": "BQ2: L1 미확장 조회",
      "type": "n8n-nodes-base.postgres",
      "typeVersion": 2.6,
      "position": [
        304,
        400
      ]
    },
    {
      "parameters": {
        "jsCode": "const items = $input.all().map(i => i.json);\nif (items.length === 0) return [];\nconst list = items.slice(0, 10).map(i => `${i.title} — ${i.days_stale}일째 대기`).join('\\n');\nconst msg = `📦 L1 정리 후 14일 이상 미확장 (${items.length}개)\\n\\n${list}\\n\\n👉 Open WebUI에서 L2 확장을 시작하세요.`;\nreturn [{json: {message: msg}}];"
      },
      "id": "node_bq2_format",
      "name": "BQ2: 알림 포맷팅",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        608,
        400
      ]
    },
    {
      "parameters": {
        "chatId": "={{ $env.TELEGRAM_ADMIN_CHAT_ID }}",
        "text": "={{ $json.message }}",
        "additionalFields": {}
      },
      "id": "node_bq2_telegram",
      "name": "BQ2: Telegram 알림",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        912,
        400
      ],
      "webhookId": "51c337ad-4c94-4e47-8f2e-d4241cd9a325"
    },
    {
      "parameters": {
        "operation": "executeQuery",
        "query": "SELECT i.id, i.title, i.status, i.level, COUNT(r.id) AS round_count, MAX(r.created_at) AS last_round_at FROM ideas i JOIN idea_ai_rounds r ON r.idea_id = i.id WHERE i.status NOT IN ('approved', 'finalized', 'rejected', 'on_hold') GROUP BY i.id, i.title, i.status, i.level HAVING COUNT(r.id) >= 3 ORDER BY round_count DESC",
        "options": {}
      },
      "id": "node_bq3_query",
      "name": "BQ3: AI 미승인 조회",
      "type": "n8n-nodes-base.postgres",
      "typeVersion": 2.6,
      "position": [
        304,
        800
      ]
    },
    {
      "parameters": {
        "jsCode": "const items = $input.all().map(i => i.json);\nif (items.length === 0) return [];\nconst list = items.slice(0, 10).map(i => `${i.title} — ${i.round_count}회 검토`).join('\\n');\nconst msg = `🔄 AI 검토 3회 이상, 아직 미승인 (${items.length}개)\\n\\n${list}\\n\\n👉 충분히 검토되었습니다. 승인 또는 보류를 결정하세요.`;\nreturn [{json: {message: msg}}];"
      },
      "id": "node_bq3_format",
      "name": "BQ3: 알림 포맷팅",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        608,
        800
      ]
    },
    {
      "parameters": {
        "chatId": "={{ $env.TELEGRAM_ADMIN_CHAT_ID }}",
        "text": "={{ $json.message }}",
        "additionalFields": {}
      },
      "id": "node_bq3_telegram",
      "name": "BQ3: Telegram 알림",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        912,
        800
      ],
      "webhookId": "c99a67c2-aa5e-4076-be04-5289acf25932"
    },
    {
      "parameters": {
        "operation": "executeQuery",
        "query": "SELECT id, title, summary, embedding FROM ideas WHERE embedding IS NOT NULL AND status NOT IN ('rejected', 'finalized') AND created_at >= NOW() - INTERVAL '90 days'",
        "options": {}
      },
      "id": "node_bq4_query",
      "name": "BQ4: 중복 의심 조회",
      "type": "n8n-nodes-base.postgres",
      "typeVersion": 2.6,
      "position": [
        304,
        1200
      ]
    },
    {
      "parameters": {
        "jsCode": "const ideas = $input.all().map(i => i.json);\nif (ideas.length < 5) return [];\nreturn [{json: {ideas: ideas}}];"
      },
      "id": "node_bq4_count",
      "name": "BQ4: 아이디어 수 확인",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        608,
        1200
      ]
    },
    {
      "parameters": {
        "agent": "conversationalAgent",
        "promptType": "define",
        "text": "={{ JSON.stringify($json.ideas) }}",
        "options": {
          "systemMessage": "다음 아이디어 목록에서 중복 또는 매우 유사한 쌍을 탐지하세요.\n코사인 유사도가 0.85 이상이거나, 제목/요약이 매우 유사한 쌍을 찾아\nJSON 배열로만 반환하세요. 다른 텍스트는 포함하지 마세요.\n\n반환 형식:\n[{\"idea_a\": {\"id\": \"...\", \"title\": \"...\"}, \"idea_b\": {\"id\": \"...\", \"title\": \"...\"}, \"similarity\": 0.90, \"reason\": \"유사한 이유\"}]\n\n중복이 없으면 빈 배열 []을 반환하세요."
        }
      },
      "id": "node_bq4_agent",
      "name": "BQ4: 중복 탐지 Agent",
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 1.7,
      "position": [
        912,
        1200
      ]
    },
    {
      "parameters": {
        "options": {}
      },
      "id": "node_bq4_model",
      "name": "BQ4: DeepSeek 모델",
      "type": "@n8n/n8n-nodes-langchain.lmChatDeepSeek",
      "typeVersion": 1,
      "position": [
        912,
        1440
      ]
    },
    {
      "parameters": {
        "jsCode": "const output = $input.first().json.output || '[]';\nlet pairs;\ntry {\n  pairs = JSON.parse(output);\n} catch(e) {\n  return [];\n}\nif (!Array.isArray(pairs) || pairs.length === 0) return [];\nconst list = pairs.slice(0, 5).map(p => `${p.idea_a.title} ↔ ${p.idea_b.title}\\n유사도: ${p.similarity}\\n이유: ${p.reason}`).join('\\n\\n');\nconst msg = `🔍 중복 의심 아이디어 발견 (${pairs.length}쌍)\\n\\n${list}`;\nreturn [{json: {message: msg}}];"
      },
      "id": "node_bq4_format",
      "name": "BQ4: 중복 결과 포맷팅",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        1200,
        1200
      ]
    },
    {
      "parameters": {
        "chatId": "={{ $env.TELEGRAM_ADMIN_CHAT_ID }}",
        "text": "={{ $json.message }}",
        "additionalFields": {}
      },
      "id": "node_bq4_telegram",
      "name": "BQ4: Telegram 알림",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        1504,
        1200
      ],
      "webhookId": "4926bb0b-9025-405e-a59e-cecb16f3c608"
    },
    {
      "parameters": {
        "operation": "executeQuery",
        "query": "SELECT i.id, i.title, i.level, COUNT(r.id) AS round_count FROM ideas i JOIN idea_ai_rounds r ON r.idea_id = i.id WHERE i.status NOT IN ('rejected', 'finalized') GROUP BY i.id, i.title, i.level HAVING COUNT(r.id) > 10",
        "options": {}
      },
      "id": "node_bq5_query",
      "name": "BQ5: AI 과다 조회",
      "type": "n8n-nodes-base.postgres",
      "typeVersion": 2.6,
      "position": [
        304,
        1808
      ]
    },
    {
      "parameters": {
        "jsCode": "const items = $input.all().map(i => i.json);\nif (items.length === 0) return [];\nconst list = items.slice(0, 10).map(i => `${i.title} — ${i.round_count}회 누적`).join('\\n');\nconst msg = `📚 AI 검토 10회 초과 — 압축 권장 (${items.length}개)\\n\\n${list}\\n\\n👉 오래된 AI 라운드를 정리하고 핵심만 남기세요.`;\nreturn [{json: {message: msg}}];"
      },
      "id": "node_bq5_format",
      "name": "BQ5: 알림 포맷팅",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        608,
        1808
      ]
    },
    {
      "parameters": {
        "chatId": "={{ $env.TELEGRAM_ADMIN_CHAT_ID }}",
        "text": "={{ $json.message }}",
        "additionalFields": {}
      },
      "id": "node_bq5_telegram",
      "name": "BQ5: Telegram 알림",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        912,
        1808
      ],
      "webhookId": "93875f1d-f8f5-447c-8eaf-c7cb1149af7a"
    },
    {
      "parameters": {
        "operation": "executeQuery",
        "query": "SELECT i.*, c.problem, c.core_value FROM ideas i LEFT JOIN idea_contents c ON c.idea_id = i.id WHERE i.updated_at >= NOW() - INTERVAL '7 days' OR i.created_at >= NOW() - INTERVAL '7 days' ORDER BY i.updated_at DESC",
        "options": {}
      },
      "id": "node_bq6_query",
      "name": "BQ6: 주간 아이디어 조회",
      "type": "n8n-nodes-base.postgres",
      "typeVersion": 2.6,
      "position": [
        304,
        2208
      ]
    },
    {
      "parameters": {
        "jsCode": "const items = $input.all().map(i => i.json);\nif (items.length === 0) return [];\nreturn [{json: {ideas: items, count: items.length}}];"
      },
      "id": "node_bq6_count",
      "name": "BQ6: 최소 수량 확인",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        608,
        2208
      ]
    },
    {
      "parameters": {
        "agent": "conversationalAgent",
        "promptType": "define",
        "text": "={{ JSON.stringify($json.ideas) }}",
        "options": {
          "systemMessage": "지난 1주간 아이디어 현황을 분석하여 주간 브리핑을 작성하세요.\n\n포함 항목:\n1. 이번 주 요약 (신규/변경/승인 수)\n2. 주목할 만한 아이디어 TOP 3\n3. 정체 중인 고위험 아이디어\n4. 이번 주 권장 액션 3가지\n5. 전체 현황 통계\n\n톤: 코치처럼 동기부여하는 방식으로"
        }
      },
      "id": "node_bq6_agent",
      "name": "BQ6: 브리핑 생성 Agent",
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 1.7,
      "position": [
        912,
        2208
      ]
    },
    {
      "parameters": {
        "model": {
          "__rl": true,
          "value": "gpt-4o-mini",
          "mode": "id"
        },
        "builtInTools": {},
        "options": {}
      },
      "id": "node_bq6_model",
      "name": "BQ6: OpenAI 모델",
      "type": "@n8n/n8n-nodes-langchain.lmChatOpenAi",
      "typeVersion": 1.3,
      "position": [
        912,
        2432
      ]
    },
    {
      "parameters": {
        "jsCode": "const output = $input.first().json.output || '';\nconst today = new Date().toISOString().split('T')[0];\nconst msg = `📊 주간 아이디어 브리핑\\n(${today} 기준)\\n\\n${output}`;\nreturn [{json: {message: msg}}];"
      },
      "id": "node_bq6_format",
      "name": "BQ6: 브리핑 포맷팅",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        1200,
        2208
      ]
    },
    {
      "parameters": {
        "chatId": "={{ $env.TELEGRAM_ADMIN_CHAT_ID }}",
        "text": "={{ $json.message }}",
        "additionalFields": {}
      },
      "id": "node_bq6_telegram",
      "name": "BQ6: Telegram 브리핑",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        1504,
        2208
      ],
      "webhookId": "8ba09b20-4071-471e-b8ed-a1cf823fb69b"
    },
    {
      "parameters": {
        "resource": "databasePage",
        "databaseId": {
          "__rl": true,
          "value": "={{ $env.NOTION_DB_ID }}",
          "mode": "id"
        },
        "title": "={{ '주간 브리핑 — ' + new Date().toISOString().split('T')[0] }}",
        "propertiesUi": {
          "propertyValues": []
        },
        "options": {}
      },
      "id": "node_bq6_notion",
      "name": "BQ6: Notion 브리핑 게시",
      "type": "n8n-nodes-base.notion",
      "typeVersion": 2.2,
      "position": [
        1504,
        2512
      ]
    }
  ],
  "connections": {
    "Schedule Trigger": {
      "main": [
        [
          {
            "node": "BQ1: inbox 방치 조회",
            "type": "main",
            "index": 0
          },
          {
            "node": "BQ2: L1 미확장 조회",
            "type": "main",
            "index": 0
          },
          {
            "node": "BQ3: AI 미승인 조회",
            "type": "main",
            "index": 0
          },
          {
            "node": "BQ4: 중복 의심 조회",
            "type": "main",
            "index": 0
          },
          {
            "node": "BQ5: AI 과다 조회",
            "type": "main",
            "index": 0
          },
          {
            "node": "BQ6: 주간 아이디어 조회",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BQ1: inbox 방치 조회": {
      "main": [
        [
          {
            "node": "BQ1: 알림 포맷팅",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BQ1: 알림 포맷팅": {
      "main": [
        [
          {
            "node": "BQ1: Telegram 알림",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BQ2: L1 미확장 조회": {
      "main": [
        [
          {
            "node": "BQ2: 알림 포맷팅",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BQ2: 알림 포맷팅": {
      "main": [
        [
          {
            "node": "BQ2: Telegram 알림",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BQ3: AI 미승인 조회": {
      "main": [
        [
          {
            "node": "BQ3: 알림 포맷팅",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BQ3: 알림 포맷팅": {
      "main": [
        [
          {
            "node": "BQ3: Telegram 알림",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BQ4: 중복 의심 조회": {
      "main": [
        [
          {
            "node": "BQ4: 아이디어 수 확인",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BQ4: 아이디어 수 확인": {
      "main": [
        [
          {
            "node": "BQ4: 중복 탐지 Agent",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BQ4: 중복 탐지 Agent": {
      "main": [
        [
          {
            "node": "BQ4: 중복 결과 포맷팅",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BQ4: DeepSeek 모델": {
      "ai_languageModel": [
        [
          {
            "node": "BQ4: 중복 탐지 Agent",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "BQ4: 중복 결과 포맷팅": {
      "main": [
        [
          {
            "node": "BQ4: Telegram 알림",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BQ5: AI 과다 조회": {
      "main": [
        [
          {
            "node": "BQ5: 알림 포맷팅",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BQ5: 알림 포맷팅": {
      "main": [
        [
          {
            "node": "BQ5: Telegram 알림",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BQ6: 주간 아이디어 조회": {
      "main": [
        [
          {
            "node": "BQ6: 최소 수량 확인",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BQ6: 최소 수량 확인": {
      "main": [
        [
          {
            "node": "BQ6: 브리핑 생성 Agent",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BQ6: 브리핑 생성 Agent": {
      "main": [
        [
          {
            "node": "BQ6: 브리핑 포맷팅",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BQ6: OpenAI 모델": {
      "ai_languageModel": [
        [
          {
            "node": "BQ6: 브리핑 생성 Agent",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "BQ6: 브리핑 포맷팅": {
      "main": [
        [
          {
            "node": "BQ6: Telegram 브리핑",
            "type": "main",
            "index": 0
          },
          {
            "node": "BQ6: Notion 브리핑 게시",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "pinData": {},
  "meta": {
    "instanceId": "e3e9f3a229a737a6f2b02bdf4155d794026607f8b17ea67779b22aae422553f9"
  }
}


```