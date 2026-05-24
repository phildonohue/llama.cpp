[34m0.00.143.277[0m [32mI [0msrv    load_model: loading model '/home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf'
[34m0.00.143.340[0m [32mI [0mcommon_init_result: fitting params to device memory ...
[34m0.00.143.340[0m [32mI [0mcommon_init_result: (for bugs during this step try to reproduce them with -fit off, or provide --verbose logs if the bug only occurs with -fit on)
[34m0.00.143.352[0m [32mI [0mcommon_params_fit_impl: getting device memory data for initial parameters:
[34m0.00.190.942[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.190.986[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.190.993[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.190.993[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.190.994[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.190.998[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.190.998[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.190.999[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.190.999[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.190.999[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.190.999[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.191.000[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.191.001[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.191.001[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.191.002[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.191.002[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.191.002[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.191.003[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.191.013[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.191.013[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.191.013[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.191.013[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.191.014[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.191.014[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.191.014[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.191.016[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.191.017[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.191.017[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.191.017[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.191.018[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.191.018[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.191.018[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.191.018[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.191.019[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.191.019[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.191.019[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.191.019[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.191.019[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.191.020[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.191.020[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.208.804[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.213.192[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.230.069[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.230.070[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.230.070[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.230.071[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.230.071[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.230.073[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.230.073[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.230.073[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.230.074[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.230.074[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.230.075[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.230.075[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.230.077[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.230.077[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.230.078[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.230.078[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.230.078[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.230.080[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.230.082[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.230.084[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.233.454[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32572 MiB free
[34m0.00.305.742[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.00.319.616[0m [32mI [0mload: 0 unused tokens
[34m0.00.319.627[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.00.319.627[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.00.319.627[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.00.319.627[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.00.319.628[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.00.319.628[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.00.319.628[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.00.319.628[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.00.319.629[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.00.319.629[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.00.319.854[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.00.321.080[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.00.321.173[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.00.321.333[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.00.323.438[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.00.323.774[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.00.326.887[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.00.331.166[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.00.332.344[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.00.333.242[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.00.333.932[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.00.334.850[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.00.343.219[0m [32mI [0mload: printing all EOG tokens:
[34m0.00.343.221[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.00.343.222[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.00.343.222[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.00.343.222[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.00.343.222[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.00.343.634[0m [32mI [0mload: special tokens cache size = 33
[34m0.00.392.747[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.00.392.757[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.00.392.758[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.00.392.758[0m [32mI [0mprint_info: no_alloc              = 1
[34m0.00.392.758[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.00.392.758[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.00.392.759[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.00.392.759[0m [32mI [0mprint_info: n_layer               = 65
[34m0.00.392.788[0m [32mI [0mprint_info: n_head                = 24
[34m0.00.392.789[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.00.392.789[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.00.392.790[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.00.392.791[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.00.392.791[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.00.392.791[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.00.392.792[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.00.392.793[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.00.392.794[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.00.392.795[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.00.392.796[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.00.392.796[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.00.392.796[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.00.392.796[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.00.392.797[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.00.392.797[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.00.392.798[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.00.392.798[0m [32mI [0mprint_info: n_expert              = 0
[34m0.00.392.798[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.00.392.798[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.00.392.798[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.00.392.798[0m [32mI [0mprint_info: causal attn           = 1
[34m0.00.392.799[0m [32mI [0mprint_info: pooling type          = -1
[34m0.00.392.799[0m [32mI [0mprint_info: rope type             = 40
[34m0.00.392.799[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.00.392.800[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.00.392.800[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.00.392.800[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.00.392.801[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.00.392.801[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.00.392.801[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.00.392.801[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.00.392.801[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.00.392.801[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.00.392.802[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.00.392.802[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.00.392.802[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.00.392.802[0m [32mI [0mprint_info: model type            = 27B
[34m0.00.392.802[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.00.392.803[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.00.392.804[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.00.392.804[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.00.392.804[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.00.392.804[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.00.392.804[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.00.392.804[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.00.392.805[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.00.392.805[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.00.392.805[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.00.392.805[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.00.392.805[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.00.392.805[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.00.392.805[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.00.392.805[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.00.392.805[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.00.392.806[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.00.392.806[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.00.392.806[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.00.392.806[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.00.392.806[0m [32mI [0mprint_info: max token length      = 256
[34m0.00.392.807[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = false, direct_io = false)
[34m0.00.392.884[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.884[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.885[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.886[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.886[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.886[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.886[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.886[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.886[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.886[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.886[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.887[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.887[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.887[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.887[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.887[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.887[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.887[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.887[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.888[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.888[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.888[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.888[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.888[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.889[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.889[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.889[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.889[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.889[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.889[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.889[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.889[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.889[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.889[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.890[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.890[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.890[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.890[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.890[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.890[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.890[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.890[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.891[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.891[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.891[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.891[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.891[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.891[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.892[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.892[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.892[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.892[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.892[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.892[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.892[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.892[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.893[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.893[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.893[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.893[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.893[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.893[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.893[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.893[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.893[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.894[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.392.953[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.00.392.961[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.00.392.965[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.00.392.968[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.00.392.972[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.00.392.976[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.00.392.978[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.00.392.983[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.00.392.986[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.00.392.989[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.00.392.992[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.00.392.994[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.00.392.997[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.00.392.999[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.00.393.003[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.00.393.006[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.00.393.008[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.00.393.011[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.00.393.014[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.00.393.017[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.00.393.019[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.00.393.022[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.00.393.025[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.00.393.027[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.00.393.030[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.00.393.033[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.00.393.036[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.00.393.038[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.00.393.040[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.00.393.043[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.00.393.045[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.00.393.048[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.00.393.051[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.00.393.053[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.00.393.056[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.00.393.059[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.00.393.062[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.00.393.065[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.00.393.067[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.00.393.070[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.00.393.072[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.00.393.074[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.00.393.077[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.00.393.079[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.00.393.082[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.00.393.084[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.00.393.087[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.00.393.092[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.00.393.094[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.00.393.097[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.00.393.102[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.00.393.105[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.00.393.107[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.00.393.110[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.00.393.112[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.00.393.115[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.00.393.117[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.00.393.120[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.00.393.123[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.00.393.126[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.00.393.128[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.00.393.131[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.00.393.133[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.00.393.136[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.00.393.138[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.00.393.140[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.00.393.143[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.00.393.145[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.00.393.147[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.00.393.151[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.00.393.153[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.00.393.156[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.00.393.158[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.00.393.161[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.00.393.163[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.00.393.166[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.00.393.168[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.00.393.170[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.00.393.173[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.00.393.175[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.00.393.178[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.00.393.181[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.00.393.183[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.00.393.185[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.00.393.188[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.00.393.190[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.00.393.193[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.00.393.195[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.00.393.198[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.00.393.200[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.00.393.202[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.00.393.206[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.00.393.208[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.00.393.210[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.00.393.213[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.00.393.215[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.00.393.217[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.00.393.220[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.00.393.222[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.00.393.225[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.00.393.228[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.00.393.231[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.00.393.233[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.00.393.239[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.00.393.242[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.00.393.244[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.00.393.247[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.00.393.249[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.00.393.251[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.00.393.254[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.00.393.256[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.00.393.259[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.00.393.261[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.00.393.264[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.00.393.267[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.00.393.270[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.00.393.272[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.00.393.275[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.00.393.277[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.00.393.280[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.00.393.282[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.00.393.285[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.00.393.287[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.00.393.290[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.00.393.292[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.00.393.296[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.00.393.298[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.00.393.301[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.00.393.303[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.00.393.306[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.00.393.308[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.00.393.311[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.00.393.317[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.00.393.320[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.00.393.322[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.00.393.325[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.00.393.328[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.00.393.331[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.00.393.333[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.00.393.336[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.00.393.339[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.00.393.342[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.00.393.344[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.00.393.346[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.00.393.349[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.00.393.352[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.00.393.354[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.00.393.357[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.00.393.360[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.00.393.362[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.00.393.365[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.00.393.367[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.00.393.370[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.00.393.374[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.00.393.376[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.00.393.379[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.00.393.390[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.00.393.393[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.00.393.396[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.00.393.399[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.00.393.401[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.00.393.404[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.00.393.407[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.00.393.409[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.00.393.412[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.00.393.415[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.00.393.417[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.00.393.420[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.00.393.422[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.00.393.426[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.00.393.428[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.00.393.431[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.00.393.434[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.00.393.436[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.00.393.439[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.00.393.441[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.00.393.444[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.00.393.447[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.00.393.449[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.00.393.453[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.00.393.457[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.00.393.459[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.00.393.462[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.00.393.464[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.00.393.467[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.00.393.469[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.00.393.472[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.00.393.474[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.00.393.476[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.00.393.479[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.00.393.481[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.00.393.484[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.00.393.488[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.00.393.490[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.00.393.493[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.00.393.495[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.00.393.498[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.00.393.500[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.00.393.503[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.00.393.505[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.00.393.508[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.00.393.510[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.00.393.513[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.00.393.516[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.00.393.519[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.00.393.521[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.00.393.525[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.00.393.528[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.00.393.530[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.00.393.535[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.00.393.538[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.00.393.541[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.00.393.543[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.00.393.546[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.00.393.549[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.00.393.552[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.00.393.554[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.00.393.557[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.00.393.559[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.00.393.562[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.00.393.565[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.00.393.567[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.00.393.570[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.00.393.572[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.00.393.575[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.00.393.578[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.00.393.580[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.00.393.583[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.00.393.585[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.00.393.588[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.00.393.590[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.00.393.593[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.00.393.595[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.00.393.598[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.00.393.600[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.00.393.603[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.00.393.606[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.00.393.609[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.00.393.611[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.00.393.614[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.00.393.616[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.00.393.619[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.00.393.621[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.00.393.623[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.00.393.626[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.00.393.629[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.00.393.631[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.00.393.635[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.00.393.637[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.00.393.640[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.00.393.642[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.00.393.645[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.00.393.647[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.00.393.650[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.00.393.652[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.00.393.655[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.00.393.657[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.00.393.660[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.00.393.663[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.00.393.667[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.00.393.669[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.00.393.672[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.00.393.677[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.00.393.679[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.00.393.682[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.00.393.685[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.00.393.687[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.00.393.689[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.00.393.692[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.00.393.694[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.00.393.698[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.00.393.700[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.00.393.703[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.00.393.705[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.00.393.708[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.00.393.710[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.00.393.713[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.00.393.715[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.00.393.718[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.00.393.720[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.00.393.722[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.00.393.726[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.00.393.728[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.00.393.731[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.00.393.733[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.00.393.736[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.00.393.738[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.00.393.741[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.00.393.744[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.00.393.746[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.00.393.748[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.00.393.751[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.00.393.754[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.00.393.757[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.00.393.759[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.00.393.762[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.00.393.764[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.00.393.767[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.00.393.769[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.00.393.772[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.00.393.774[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.00.393.777[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.00.393.779[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.00.393.784[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.00.393.787[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.00.393.789[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.00.393.792[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.00.393.794[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.00.393.797[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.00.393.799[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.00.393.802[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.00.393.828[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.00.393.832[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.00.393.834[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.00.393.838[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.00.393.843[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.00.393.846[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.00.393.848[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.00.393.851[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.00.393.853[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.00.393.856[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.00.393.858[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.00.393.861[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.00.393.864[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.00.393.866[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.00.393.870[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.00.393.872[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.00.393.875[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.00.393.877[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.00.393.880[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.00.393.883[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.00.393.885[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.00.393.888[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.00.393.890[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.00.393.893[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.00.393.895[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.00.393.899[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.00.393.901[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.00.393.904[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.00.393.907[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.00.393.909[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.00.393.912[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.00.393.914[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.00.393.917[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.00.393.919[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.00.393.922[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.00.393.924[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.00.393.927[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.00.393.930[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.00.393.933[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.00.393.936[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.00.393.938[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.00.393.941[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.00.393.943[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.00.393.946[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.00.393.948[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.00.393.951[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.00.393.953[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.00.393.956[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.00.393.959[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.00.393.962[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.00.393.964[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.00.393.967[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.00.393.969[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.00.393.972[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.00.393.976[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.00.393.978[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.00.393.981[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.00.393.986[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.00.393.989[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.00.393.992[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.00.393.995[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.00.393.997[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.00.394.000[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.00.394.003[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.00.394.005[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.00.394.008[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.00.394.011[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.00.394.014[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.00.394.017[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.00.394.019[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.00.394.022[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.00.394.025[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.00.394.028[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.00.394.030[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.00.394.033[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.00.394.035[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.00.394.038[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.00.394.040[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.00.394.043[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.00.394.046[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.00.394.048[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.00.394.052[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.00.394.055[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.00.394.057[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.00.394.060[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.00.394.062[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.00.394.065[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.00.394.068[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.00.394.070[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.00.394.073[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.00.394.076[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.00.394.078[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.00.394.084[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.00.394.086[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.00.394.089[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.00.394.092[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.00.394.095[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.00.394.097[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.00.394.100[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.00.394.103[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.00.394.106[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.00.394.108[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.00.394.111[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.00.394.114[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.00.394.117[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.00.394.120[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.00.394.123[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.00.394.127[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.00.394.129[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.00.394.132[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.00.394.138[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.00.394.141[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.00.394.143[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.00.394.146[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.00.394.150[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.00.394.152[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.00.394.155[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.00.394.158[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.00.394.161[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.00.394.163[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.00.394.166[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.00.394.169[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.00.394.171[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.00.394.174[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.00.394.177[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.00.394.180[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.00.394.183[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.00.394.186[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.00.394.188[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.00.394.192[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.00.394.194[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.00.394.197[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.00.394.200[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.00.394.203[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.00.394.206[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.00.394.208[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.00.394.211[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.00.394.215[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.00.394.217[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.00.394.220[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.00.394.223[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.00.394.225[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.00.394.228[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.00.394.231[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.00.394.233[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.00.394.236[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.00.394.239[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.00.394.242[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.00.394.245[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.00.394.248[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.00.394.251[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.00.394.253[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.00.394.256[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.00.394.259[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.00.394.261[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.00.394.264[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.00.394.267[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.00.394.269[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.00.394.272[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.00.394.276[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.00.394.279[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.00.394.282[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.00.394.285[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.00.394.291[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.00.394.294[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.00.394.296[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.00.394.299[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.00.394.302[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.00.394.304[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.00.394.307[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.00.394.311[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.00.394.317[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.00.394.319[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.00.394.322[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.00.394.325[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.00.394.328[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.00.394.331[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.00.394.333[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.00.394.336[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.00.394.339[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.00.394.342[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.00.394.346[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.00.394.348[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.00.394.352[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.00.394.354[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.00.394.357[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.00.394.360[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.00.394.363[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.00.394.366[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.00.394.369[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.00.394.371[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.00.394.374[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.00.394.378[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.00.394.381[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.00.394.383[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.00.394.386[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.00.394.389[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.00.394.392[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.00.394.395[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.00.394.398[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.00.394.401[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.00.394.404[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.00.394.407[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.00.394.411[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.00.394.413[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.00.394.416[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.00.394.419[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.00.394.423[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.00.394.426[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.00.394.429[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.00.394.431[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.00.394.434[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.00.394.437[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.00.394.441[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.00.394.444[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.00.394.448[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.00.394.454[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.00.394.457[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.00.394.460[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.00.394.463[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.00.394.465[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.00.394.468[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.00.394.471[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.00.394.474[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.00.394.477[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.00.394.480[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.00.394.484[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.00.394.487[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.00.394.489[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.00.394.492[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.00.394.495[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.00.394.498[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.00.394.501[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.00.394.504[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.00.394.506[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.00.394.509[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.00.394.512[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.00.394.516[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.00.394.519[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.00.394.522[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.00.394.525[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.00.394.528[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.00.394.530[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.00.394.533[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.00.394.536[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.00.394.539[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.00.394.542[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.00.394.544[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.00.394.548[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.00.394.551[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.00.394.554[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.00.394.557[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.00.394.559[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.00.394.562[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.00.394.565[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.00.394.568[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.00.394.571[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.00.394.573[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.00.394.576[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.00.394.580[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.00.394.583[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.00.394.586[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.00.394.588[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.00.394.591[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.00.394.595[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.00.394.597[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.00.394.601[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.00.394.604[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.00.394.607[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.00.394.613[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.00.394.617[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.00.394.620[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.00.394.623[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.00.394.626[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.00.394.629[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.00.394.632[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.00.394.635[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.00.394.638[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.00.394.640[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.00.394.643[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.00.394.646[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.00.394.650[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.00.394.653[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.00.394.656[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.00.394.659[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.00.394.662[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.00.394.664[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.00.394.667[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.00.394.670[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.00.394.673[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.00.394.676[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.00.394.679[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.00.394.683[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.00.394.685[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.00.394.688[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.00.394.691[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.00.394.694[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.00.394.697[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.00.394.700[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.00.394.703[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.00.394.705[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.00.394.708[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.00.394.711[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.00.394.714[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.00.394.718[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.00.394.720[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.00.394.723[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.00.394.726[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.00.394.729[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.00.394.732[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.00.394.735[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.00.394.738[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.00.394.741[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.00.394.743[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.00.394.746[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.00.394.750[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.00.394.753[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.00.394.756[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.00.394.758[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.00.394.762[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.00.394.765[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.00.394.768[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.00.394.774[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.00.394.777[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.00.394.780[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.00.394.783[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.00.394.786[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.00.394.789[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.00.394.793[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.00.394.795[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.00.394.798[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.00.394.801[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.00.394.804[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.00.394.807[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.00.394.810[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.00.394.813[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.00.394.815[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.00.394.819[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.00.394.822[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.00.394.825[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.00.394.827[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.00.394.830[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.00.394.833[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.00.394.836[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.00.394.839[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.00.394.842[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.00.394.845[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.00.394.847[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.00.394.851[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.00.394.854[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.00.394.857[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.00.394.860[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.00.394.862[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.00.394.865[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.00.394.868[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.00.394.871[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.00.394.874[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.00.394.876[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.00.394.879[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.00.394.883[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.00.394.886[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.00.394.889[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.00.394.891[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.00.394.894[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.00.394.897[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.00.394.900[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.00.394.903[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.00.394.905[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.00.394.908[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.00.394.911[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.00.394.914[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.00.394.917[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.00.394.921[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.00.394.924[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.00.394.927[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.00.394.933[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.00.394.936[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.00.394.939[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.00.394.942[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.00.394.945[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.00.394.947[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.00.394.952[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.00.394.955[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.00.394.958[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.00.394.961[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.00.394.963[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.00.394.966[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.00.394.969[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.00.394.972[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.00.394.975[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.00.394.978[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.00.394.981[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.00.394.984[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.00.394.987[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.00.394.990[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.00.394.993[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.00.394.996[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.00.394.999[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.00.395.002[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.00.395.005[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.00.395.008[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.00.395.011[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.00.395.014[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.00.395.017[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.00.395.021[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.00.395.024[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.00.395.027[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.00.395.030[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.00.395.033[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.00.395.036[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.00.395.039[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.00.395.042[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.00.395.045[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.00.395.048[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.00.395.051[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.00.395.055[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.00.395.058[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.00.395.061[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.00.395.064[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.00.395.067[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.00.395.070[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.00.395.072[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.00.395.075[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.00.395.078[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.00.395.082[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.00.395.086[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.00.395.090[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.00.395.093[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.00.395.099[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.00.395.102[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.00.395.105[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.00.395.108[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.00.395.111[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.00.395.114[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.00.395.117[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.00.395.120[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.00.395.123[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.00.395.128[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.00.395.131[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.00.395.134[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.00.395.137[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.00.395.140[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.00.395.143[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.00.395.146[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.00.395.149[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.00.395.152[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.00.395.155[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.00.395.158[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.00.395.162[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.00.395.165[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.00.395.168[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.00.395.171[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.00.395.174[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.00.395.177[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.00.395.180[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.00.395.183[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.00.395.186[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.00.395.189[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.00.395.191[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.00.395.195[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.00.395.198[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.00.395.201[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.00.395.204[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.00.395.207[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.00.395.210[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.00.395.213[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.00.395.216[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.00.395.219[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.00.395.222[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.00.395.225[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.00.395.228[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.00.395.232[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.00.395.235[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.00.395.238[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.00.395.240[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.00.395.243[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.00.395.246[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.00.395.249[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.00.395.254[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.00.395.256[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.00.395.259[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.00.395.266[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.00.395.270[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.00.395.273[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.00.395.276[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.00.395.279[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.00.395.282[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.00.395.285[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.00.395.288[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.00.395.291[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.00.395.294[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.00.395.297[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.00.395.300[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.00.395.303[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.00.395.306[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.00.395.309[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.00.395.314[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.00.395.317[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.00.395.320[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.00.395.323[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.00.395.326[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.00.395.329[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.00.395.332[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.00.395.335[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.00.395.340[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.00.395.343[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.00.395.346[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.00.395.349[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.00.395.352[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.00.395.356[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.00.395.359[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.00.395.362[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.00.395.365[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.00.395.368[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.00.395.371[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.00.395.376[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.00.395.379[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.00.395.382[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.00.395.386[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.00.395.389[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.00.395.392[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.00.395.395[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.00.395.399[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.00.395.402[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.00.395.405[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.00.395.408[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.00.395.413[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.00.395.416[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.00.395.419[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.00.395.422[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.00.395.426[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.00.395.432[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.00.395.435[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.00.395.438[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.00.395.445[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.00.395.449[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.00.395.452[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.00.395.456[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.00.395.459[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.00.395.463[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.00.395.466[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.00.395.470[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.00.395.475[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.00.395.478[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.00.395.482[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.00.395.489[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.00.395.493[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.00.395.497[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.00.395.501[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.00.395.504[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.00.395.508[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.00.395.512[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.00.395.515[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.00.395.519[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.00.395.526[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.00.396.557[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.00.396.634[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.00.396.635[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.00.396.635[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.00.396.637[0m [32mI [0mload_tensors:          CPU model buffer size =     0.00 MiB
[34m0.00.396.637[0m [32mI [0mload_tensors:        SYCL0 model buffer size =     0.00 MiB
[34m0.00.399.459[0m [32mI [0mllama_context: constructing llama_context
[34m0.00.399.461[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.00.399.461[0m [32mI [0mllama_context: n_ctx         = 262144
[34m0.00.399.461[0m [32mI [0mllama_context: n_ctx_seq     = 262144
[34m0.00.399.461[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.00.399.461[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.00.399.461[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.00.399.462[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.00.399.462[0m [32mI [0mllama_context: kv_unified    = false
[34m0.00.399.463[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.00.399.464[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.00.399.464[0m [32mI [0mllama_context: n_rs_seq      = 4
[34m0.00.399.467[0m [32mI [0mBuild with Macros:
[34m0.00.399.468[0m [32mI [0m  GGML_SYCL_FORCE_MMQ: no
[34m0.00.399.468[0m [32mI [0m  GGML_SYCL_F16: yes
[34m0.00.399.468[0m [32mI [0m  GGML_SYCL_GRAPH: yes
[34m0.00.399.468[0m [32mI [0m  GGML_SYCL_DNNL: yes
[34m0.00.399.468[0m [32mI [0m  GGML_SYCL_SUPPORT_LEVEL_ZERO: yes
[34m0.00.399.468[0m [32mI [0mRunning with Environment Variables:
[34m0.00.399.468[0m [32mI [0m  GGML_SYCL_DEBUG: 0
[34m0.00.399.468[0m [32mI [0m  GGML_SYCL_DISABLE_OPT: 0
[34m0.00.399.468[0m [32mI [0m  GGML_SYCL_DISABLE_GRAPH: 1
[34m0.00.399.468[0m [32mI [0m  GGML_SYCL_ENABLE_LEVEL_ZERO: 1
[34m0.00.399.469[0m [32mI [0m  GGML_SYCL_DISABLE_DNN: 0
[34m0.00.399.469[0m [32mI [0m  GGML_SYCL_PRIORITIZE_DMMV: 0
[34m0.00.399.469[0m [32mI [0m  GGML_SYCL_USE_ASYNC_MEM_OP: 1
[34m0.00.399.469[0m [32mI [0m  GGML_SYCL_ENABLE_FLASH_ATTN: 1
[34m0.00.399.470[0m [32mI [0mFound 1 SYCL devices:
[34m0.00.399.471[0m [32mI [0m|  |                   |                                       |       |Max    |        |Max  |Global |                     |
[34m0.00.399.471[0m [32mI [0m|  |                   |                                       |       |compute|Max work|sub  |mem    |                     |
[34m0.00.399.471[0m [32mI [0m|ID|        Device Type|                                   Name|Version|units  |group   |group|size   |       Driver version|
[34m0.00.399.471[0m [32mI [0m|--|-------------------|---------------------------------------|-------|-------|--------|-----|-------|---------------------|
[34m0.00.399.508[0m [32mI [0m| 0| [level_zero:gpu:0]|                Intel Graphics [0xe223]|   20.2|    256|    1024|   32| 34242M|         1.15.37833+4|
[34m0.00.399.508[0m [32mI [0mSYCL Optimization Feature:
[34m0.00.399.508[0m [32mI [0m|ID|        Device Type|Reorder|
[34m0.00.399.508[0m [32mI [0m|--|-------------------|-------|
[34m0.00.399.511[0m [32mI [0m| 0| [level_zero:gpu:0]|      Y|
[34m0.00.399.518[0m [33mD set_abort_callback: call
[0m[34m0.00.399.569[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.00.402.294[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.00.402.295[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.00.402.295[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.00.402.297[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.00.402.302[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.00.402.303[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.00.402.303[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.00.402.303[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.00.402.304[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.00.402.304[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.00.402.304[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.00.402.304[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.00.402.305[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.00.402.305[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.00.402.305[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.00.402.305[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.00.402.306[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.00.402.306[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.00.402.307[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.00.402.307[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.00.402.307[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.00.402.307[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.00.402.307[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.00.402.308[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.00.402.308[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.00.402.308[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.00.402.308[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.00.402.308[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.00.402.309[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.00.402.309[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.00.402.309[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.00.402.309[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.00.402.309[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.00.402.309[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.00.402.309[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.00.402.310[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.00.402.311[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.00.402.311[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.00.402.311[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.00.402.311[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.00.402.312[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.00.402.312[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.00.402.312[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.00.402.312[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.00.402.320[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.00.402.320[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.00.402.320[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.00.402.320[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.00.402.320[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.00.402.320[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.00.402.321[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.00.402.321[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.00.402.321[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.00.402.321[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.00.402.321[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.00.402.321[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.00.402.323[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.00.402.323[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.00.402.323[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.00.402.323[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.00.402.324[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.00.402.324[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.00.402.324[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.00.402.324[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.00.402.324[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.00.402.325[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size =     0.00 MiB
[34m0.00.402.327[0m [32mI [0mllama_kv_cache: size = 16384.00 MiB (262144 cells,  16 layers,  1/1 seqs), K (f16): 8192.00 MiB, V (f16): 8192.00 MiB
[34m0.00.402.328[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.00.402.328[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.00.402.330[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.00.402.333[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.00.402.333[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.00.402.333[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.00.402.333[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.00.402.334[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.00.402.334[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.00.402.334[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.00.402.334[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.00.402.334[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.00.402.335[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.00.402.335[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.00.402.335[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.00.402.335[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.00.402.336[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.00.402.336[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.00.402.336[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.00.402.336[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.00.402.336[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.00.402.336[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.00.402.337[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.00.402.337[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.00.402.337[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.00.402.337[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.00.402.337[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.00.402.338[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.00.402.338[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.00.402.338[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.00.402.338[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.00.402.338[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.00.402.338[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.00.402.339[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.00.402.339[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.00.402.339[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.00.402.339[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.00.402.339[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.00.402.340[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.00.402.340[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.00.402.340[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.00.402.340[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.00.402.340[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.00.402.340[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.00.402.341[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.00.402.341[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.00.402.341[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.00.402.341[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.00.402.341[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.00.402.342[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.00.402.342[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.00.402.342[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.00.402.342[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.00.402.342[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.00.402.342[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.00.402.343[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.00.402.343[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.00.402.343[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.00.402.343[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.00.402.343[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.00.402.344[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.00.402.344[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.00.402.344[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.00.402.344[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.00.402.344[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.00.402.345[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.00.402.345[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.00.433.373[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   748.12 MiB
[34m0.00.433.382[0m [32mI [0mllama_memory_recurrent: size =  748.12 MiB (     1 cells,  65 layers,  1 seqs  4 rs_seq), R (f32):   28.12 MiB, S (f32):  720.00 MiB
[34m0.00.433.384[0m [33mD llama_context: enumerating backends
[0m[34m0.00.433.389[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.00.433.391[0m [32mI [0msched_reserve: reserving ...
[34m0.00.433.394[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.00.441.141[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.00.441.148[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.00.441.150[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.442.017[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.00.442.018[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.00.442.019[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.442.701[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.00.442.702[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.00.443.357[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.00.443.358[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.444.570[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.445.239[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.445.887[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   824.02 MiB
[34m0.00.445.888[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   532.02 MiB
[34m0.00.445.888[0m [32mI [0msched_reserve: graph nodes  = 4904
[34m0.00.445.888[0m [32mI [0msched_reserve: graph splits = 2
[34m0.00.445.890[0m [32mI [0msched_reserve: reserve took 12.50 ms, sched copies = 1
[34m0.00.446.072[0m [32mI [0mcommon_memory_breakdown_print: | memory breakdown [MiB]                 | total    free     self   model   context   compute    unaccounted |
[34m0.00.446.073[0m [32mI [0mcommon_memory_breakdown_print: |   - SYCL0 (Intel(R) Graphics [0xe223]) | 32656 = 31759 + (34343 = 16386 +   17132 +     824) +      -33447 |
[34m0.00.446.073[0m [32mI [0mcommon_memory_breakdown_print: |   - Host                               |                   1214 =   682 +       0 +     532                |
[34m0.00.471.593[0m [32mI [0mcommon_params_fit_impl: projected to use 34343 MiB of device memory vs. 31759 MiB of free device memory
[34m0.00.471.595[0m [32mI [0mcommon_params_fit_impl: cannot meet free memory target of 1024 MiB, need to reduce device memory by 3607 MiB
[34m0.00.501.901[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.501.919[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.501.922[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.501.922[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.501.923[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.501.926[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.501.926[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.501.927[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.501.927[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.501.927[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.501.927[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.501.927[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.501.928[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.501.929[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.501.929[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.501.929[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.501.930[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.501.930[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.501.934[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.501.935[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.501.935[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.501.935[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.501.935[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.501.936[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.501.936[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.501.937[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.501.938[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.501.939[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.501.939[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.501.939[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.501.940[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.501.940[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.501.940[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.501.940[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.501.940[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.501.941[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.501.941[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.501.941[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.501.941[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.501.941[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.518.616[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.523.009[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.539.536[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.539.538[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.539.538[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.539.538[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.539.539[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.539.541[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.539.541[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.539.542[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.539.542[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.539.543[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.539.543[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.539.543[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.539.544[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.539.544[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.539.544[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.539.545[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.539.545[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.539.546[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.539.546[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.539.548[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.539.608[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32508 MiB free
[34m0.00.604.654[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.00.617.685[0m [32mI [0mload: 0 unused tokens
[34m0.00.617.693[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.00.617.693[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.00.617.694[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.00.617.694[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.00.617.695[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.00.617.695[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.00.617.695[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.00.617.695[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.00.617.695[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.00.617.696[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.00.617.918[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.00.619.138[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.00.619.206[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.00.619.383[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.00.621.479[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.00.621.798[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.00.624.944[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.00.629.237[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.00.630.453[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.00.631.338[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.00.632.014[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.00.632.894[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.00.641.258[0m [32mI [0mload: printing all EOG tokens:
[34m0.00.641.260[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.00.641.260[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.00.641.260[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.00.641.260[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.00.641.260[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.00.641.628[0m [32mI [0mload: special tokens cache size = 33
[34m0.00.690.865[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.00.690.872[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.00.690.872[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.00.690.872[0m [32mI [0mprint_info: no_alloc              = 1
[34m0.00.690.872[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.00.690.872[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.00.690.872[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.00.690.873[0m [32mI [0mprint_info: n_layer               = 65
[34m0.00.690.876[0m [32mI [0mprint_info: n_head                = 24
[34m0.00.690.877[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.00.690.877[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.00.690.877[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.00.690.878[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.00.690.878[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.00.690.878[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.00.690.879[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.00.690.879[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.00.690.880[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.00.690.881[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.00.690.882[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.00.690.882[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.00.690.882[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.00.690.882[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.00.690.882[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.00.690.882[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.00.690.883[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.00.690.883[0m [32mI [0mprint_info: n_expert              = 0
[34m0.00.690.883[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.00.690.883[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.00.690.883[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.00.690.884[0m [32mI [0mprint_info: causal attn           = 1
[34m0.00.690.884[0m [32mI [0mprint_info: pooling type          = -1
[34m0.00.690.884[0m [32mI [0mprint_info: rope type             = 40
[34m0.00.690.884[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.00.690.885[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.00.690.885[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.00.690.885[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.00.690.885[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.00.690.886[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.00.690.886[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.00.690.886[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.00.690.886[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.00.690.886[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.00.690.886[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.00.690.886[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.00.690.886[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.00.690.887[0m [32mI [0mprint_info: model type            = 27B
[34m0.00.690.887[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.00.690.887[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.00.690.888[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.00.690.888[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.00.690.888[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.00.690.888[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.00.690.888[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.00.690.888[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.00.690.889[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.00.690.889[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.00.690.889[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.00.690.889[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.00.690.889[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.00.690.889[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.00.690.889[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.00.690.889[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.00.690.889[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.00.690.890[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.00.690.890[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.00.690.890[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.00.690.890[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.00.690.890[0m [32mI [0mprint_info: max token length      = 256
[34m0.00.690.890[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = false, direct_io = false)
[34m0.00.690.940[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.941[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.941[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.941[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.950[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.950[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.950[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.950[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.950[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.950[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.951[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.951[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.951[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.951[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.951[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.951[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.951[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.951[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.952[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.952[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.952[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.952[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.952[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.952[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.952[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.952[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.952[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.952[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.953[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.953[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.953[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.953[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.953[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.953[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.953[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.953[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.953[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.953[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.954[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.954[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.954[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.954[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.954[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.954[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.954[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.954[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.954[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.954[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.955[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.955[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.955[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.955[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.955[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.955[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.955[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.955[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.955[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.956[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.956[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.956[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.956[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.956[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.956[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.956[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.956[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.690.956[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.691.018[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.00.691.024[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.00.691.027[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.00.691.030[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.00.691.035[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.00.691.038[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.00.691.040[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.00.691.044[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.00.691.047[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.00.691.050[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.00.691.053[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.00.691.055[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.00.691.058[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.00.691.060[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.00.691.066[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.00.691.078[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.00.691.081[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.00.691.084[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.00.691.087[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.00.691.090[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.00.691.092[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.00.691.095[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.00.691.098[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.00.691.101[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.00.691.103[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.00.691.106[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.00.691.110[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.00.691.112[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.00.691.115[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.00.691.117[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.00.691.120[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.00.691.123[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.00.691.126[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.00.691.129[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.00.691.131[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.00.691.134[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.00.691.137[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.00.691.141[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.00.691.143[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.00.691.146[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.00.691.148[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.00.691.151[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.00.691.153[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.00.691.156[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.00.691.160[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.00.691.163[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.00.691.183[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.00.691.187[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.00.691.191[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.00.691.194[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.00.691.201[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.00.691.203[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.00.691.206[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.00.691.208[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.00.691.211[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.00.691.213[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.00.691.216[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.00.691.219[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.00.691.222[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.00.691.225[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.00.691.228[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.00.691.231[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.00.691.233[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.00.691.236[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.00.691.238[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.00.691.241[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.00.691.243[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.00.691.246[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.00.691.249[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.00.691.252[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.00.691.255[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.00.691.258[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.00.691.260[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.00.691.263[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.00.691.266[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.00.691.269[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.00.691.271[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.00.691.273[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.00.691.276[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.00.691.279[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.00.691.282[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.00.691.285[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.00.691.287[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.00.691.290[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.00.691.292[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.00.691.295[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.00.691.297[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.00.691.300[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.00.691.302[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.00.691.305[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.00.691.307[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.00.691.310[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.00.691.318[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.00.691.321[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.00.691.323[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.00.691.326[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.00.691.328[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.00.691.331[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.00.691.334[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.00.691.336[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.00.691.340[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.00.691.343[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.00.691.345[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.00.691.352[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.00.691.354[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.00.691.357[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.00.691.360[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.00.691.362[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.00.691.365[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.00.691.367[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.00.691.370[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.00.691.373[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.00.691.375[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.00.691.378[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.00.691.381[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.00.691.385[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.00.691.387[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.00.691.390[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.00.691.393[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.00.691.395[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.00.691.398[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.00.691.400[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.00.691.403[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.00.691.405[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.00.691.408[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.00.691.411[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.00.691.415[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.00.691.418[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.00.691.420[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.00.691.423[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.00.691.425[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.00.691.428[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.00.691.432[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.00.691.434[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.00.691.436[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.00.691.439[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.00.691.441[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.00.691.445[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.00.691.448[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.00.691.450[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.00.691.453[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.00.691.456[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.00.691.458[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.00.691.461[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.00.691.463[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.00.691.466[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.00.691.468[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.00.691.471[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.00.691.474[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.00.691.477[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.00.691.479[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.00.691.482[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.00.691.485[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.00.691.489[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.00.691.491[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.00.691.494[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.00.691.500[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.00.691.502[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.00.691.505[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.00.691.508[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.00.691.511[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.00.691.513[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.00.691.516[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.00.691.519[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.00.691.522[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.00.691.524[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.00.691.527[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.00.691.529[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.00.691.532[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.00.691.534[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.00.691.538[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.00.691.540[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.00.691.543[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.00.691.545[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.00.691.548[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.00.691.550[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.00.691.553[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.00.691.556[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.00.691.558[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.00.691.561[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.00.691.564[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.00.691.567[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.00.691.570[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.00.691.572[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.00.691.575[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.00.691.577[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.00.691.580[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.00.691.582[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.00.691.585[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.00.691.587[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.00.691.590[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.00.691.593[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.00.691.596[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.00.691.599[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.00.691.601[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.00.691.604[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.00.691.606[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.00.691.609[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.00.691.611[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.00.691.614[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.00.691.616[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.00.691.618[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.00.691.621[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.00.691.623[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.00.691.627[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.00.691.629[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.00.691.633[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.00.691.636[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.00.691.638[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.00.691.643[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.00.691.646[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.00.691.649[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.00.691.651[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.00.691.654[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.00.691.656[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.00.691.660[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.00.691.662[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.00.691.665[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.00.691.668[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.00.691.670[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.00.691.673[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.00.691.675[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.00.691.678[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.00.691.680[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.00.691.683[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.00.691.686[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.00.691.689[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.00.691.691[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.00.691.694[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.00.691.696[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.00.691.699[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.00.691.702[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.00.691.704[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.00.691.707[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.00.691.709[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.00.691.712[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.00.691.714[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.00.691.718[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.00.691.720[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.00.691.723[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.00.691.725[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.00.691.728[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.00.691.730[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.00.691.733[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.00.691.735[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.00.691.738[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.00.691.740[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.00.691.743[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.00.691.746[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.00.691.749[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.00.691.751[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.00.691.754[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.00.691.756[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.00.691.759[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.00.691.761[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.00.691.764[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.00.691.766[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.00.691.769[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.00.691.772[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.00.691.776[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.00.691.779[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.00.691.781[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.00.691.786[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.00.691.789[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.00.691.791[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.00.691.794[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.00.691.796[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.00.691.799[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.00.691.801[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.00.691.804[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.00.691.807[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.00.691.810[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.00.691.813[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.00.691.816[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.00.691.818[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.00.691.821[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.00.691.823[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.00.691.826[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.00.691.828[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.00.691.831[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.00.691.833[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.00.691.836[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.00.691.839[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.00.691.842[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.00.691.845[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.00.691.847[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.00.691.850[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.00.691.852[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.00.691.855[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.00.691.858[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.00.691.860[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.00.691.862[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.00.691.865[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.00.691.868[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.00.691.871[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.00.691.873[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.00.691.876[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.00.691.878[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.00.691.881[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.00.691.883[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.00.691.886[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.00.691.888[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.00.691.891[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.00.691.893[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.00.691.897[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.00.691.899[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.00.691.902[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.00.691.904[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.00.691.907[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.00.691.909[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.00.691.912[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.00.691.915[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.00.691.918[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.00.691.921[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.00.691.923[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.00.691.931[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.00.691.934[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.00.691.936[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.00.691.939[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.00.691.941[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.00.691.944[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.00.691.946[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.00.691.949[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.00.691.951[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.00.691.954[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.00.691.956[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.00.691.960[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.00.691.963[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.00.691.965[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.00.691.968[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.00.691.970[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.00.691.973[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.00.691.975[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.00.691.977[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.00.691.980[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.00.691.982[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.00.691.985[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.00.691.988[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.00.691.991[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.00.691.993[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.00.691.996[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.00.691.998[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.00.692.001[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.00.692.003[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.00.692.006[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.00.692.008[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.00.692.011[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.00.692.013[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.00.692.017[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.00.692.019[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.00.692.022[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.00.692.025[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.00.692.027[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.00.692.030[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.00.692.032[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.00.692.034[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.00.692.037[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.00.692.039[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.00.692.042[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.00.692.045[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.00.692.048[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.00.692.050[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.00.692.053[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.00.692.055[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.00.692.058[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.00.692.061[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.00.692.064[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.00.692.066[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.00.692.072[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.00.692.074[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.00.692.077[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.00.692.080[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.00.692.083[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.00.692.085[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.00.692.088[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.00.692.091[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.00.692.093[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.00.692.096[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.00.692.099[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.00.692.101[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.00.692.104[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.00.692.106[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.00.692.110[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.00.692.112[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.00.692.115[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.00.692.117[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.00.692.120[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.00.692.122[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.00.692.125[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.00.692.128[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.00.692.130[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.00.692.133[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.00.692.136[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.00.692.139[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.00.692.142[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.00.692.144[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.00.692.147[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.00.692.150[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.00.692.152[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.00.692.155[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.00.692.157[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.00.692.160[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.00.692.163[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.00.692.166[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.00.692.170[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.00.692.172[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.00.692.175[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.00.692.178[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.00.692.180[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.00.692.183[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.00.692.185[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.00.692.188[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.00.692.191[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.00.692.193[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.00.692.196[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.00.692.199[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.00.692.202[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.00.692.205[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.00.692.209[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.00.692.211[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.00.692.214[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.00.692.220[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.00.692.223[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.00.692.226[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.00.692.228[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.00.692.231[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.00.692.235[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.00.692.237[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.00.692.240[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.00.692.243[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.00.692.246[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.00.692.248[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.00.692.251[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.00.692.254[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.00.692.256[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.00.692.259[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.00.692.262[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.00.692.265[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.00.692.268[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.00.692.270[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.00.692.273[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.00.692.276[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.00.692.279[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.00.692.281[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.00.692.284[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.00.692.287[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.00.692.290[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.00.692.292[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.00.692.295[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.00.692.298[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.00.692.301[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.00.692.303[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.00.692.306[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.00.692.309[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.00.692.311[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.00.692.316[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.00.692.319[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.00.692.321[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.00.692.324[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.00.692.327[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.00.692.330[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.00.692.333[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.00.692.336[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.00.692.339[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.00.692.341[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.00.692.344[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.00.692.347[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.00.692.349[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.00.692.352[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.00.692.355[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.00.692.358[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.00.692.363[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.00.692.366[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.00.692.368[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.00.692.375[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.00.692.378[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.00.692.380[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.00.692.383[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.00.692.386[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.00.692.389[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.00.692.391[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.00.692.395[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.00.692.398[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.00.692.401[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.00.692.404[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.00.692.407[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.00.692.409[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.00.692.412[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.00.692.415[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.00.692.417[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.00.692.421[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.00.692.424[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.00.692.427[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.00.692.430[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.00.692.433[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.00.692.436[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.00.692.438[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.00.692.441[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.00.692.444[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.00.692.446[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.00.692.449[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.00.692.451[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.00.692.454[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.00.692.457[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.00.692.460[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.00.692.463[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.00.692.465[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.00.692.468[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.00.692.471[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.00.692.474[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.00.692.477[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.00.692.480[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.00.692.483[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.00.692.485[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.00.692.488[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.00.692.492[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.00.692.495[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.00.692.497[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.00.692.500[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.00.692.503[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.00.692.505[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.00.692.508[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.00.692.511[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.00.692.514[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.00.692.518[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.00.692.520[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.00.692.524[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.00.692.530[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.00.692.533[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.00.692.536[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.00.692.539[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.00.692.541[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.00.692.544[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.00.692.547[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.00.692.550[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.00.692.553[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.00.692.556[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.00.692.559[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.00.692.562[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.00.692.565[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.00.692.568[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.00.692.571[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.00.692.573[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.00.692.576[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.00.692.579[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.00.692.582[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.00.692.584[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.00.692.587[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.00.692.590[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.00.692.594[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.00.692.597[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.00.692.600[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.00.692.602[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.00.692.605[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.00.692.608[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.00.692.611[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.00.692.614[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.00.692.616[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.00.692.619[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.00.692.622[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.00.692.626[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.00.692.628[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.00.692.631[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.00.692.634[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.00.692.637[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.00.692.640[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.00.692.643[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.00.692.646[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.00.692.648[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.00.692.651[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.00.692.654[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.00.692.658[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.00.692.660[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.00.692.663[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.00.692.666[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.00.692.669[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.00.692.672[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.00.692.676[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.00.692.679[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.00.692.682[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.00.692.688[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.00.692.691[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.00.692.695[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.00.692.698[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.00.692.700[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.00.692.703[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.00.692.706[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.00.692.709[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.00.692.712[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.00.692.715[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.00.692.718[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.00.692.721[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.00.692.724[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.00.692.727[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.00.692.730[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.00.692.733[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.00.692.736[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.00.692.738[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.00.692.741[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.00.692.744[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.00.692.747[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.00.692.750[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.00.692.752[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.00.692.755[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.00.692.759[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.00.692.762[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.00.692.765[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.00.692.768[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.00.692.770[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.00.692.773[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.00.692.776[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.00.692.779[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.00.692.782[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.00.692.785[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.00.692.788[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.00.692.792[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.00.692.794[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.00.692.797[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.00.692.800[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.00.692.803[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.00.692.806[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.00.692.808[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.00.692.811[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.00.692.814[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.00.692.816[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.00.692.819[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.00.692.822[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.00.692.825[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.00.692.828[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.00.692.831[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.00.692.835[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.00.692.838[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.00.692.840[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.00.692.846[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.00.692.849[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.00.692.852[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.00.692.855[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.00.692.858[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.00.692.861[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.00.692.864[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.00.692.867[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.00.692.870[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.00.692.873[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.00.692.876[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.00.692.879[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.00.692.882[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.00.692.884[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.00.692.887[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.00.692.890[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.00.692.894[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.00.692.897[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.00.692.899[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.00.692.902[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.00.692.905[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.00.692.908[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.00.692.911[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.00.692.914[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.00.692.916[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.00.692.919[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.00.692.922[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.00.692.927[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.00.692.930[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.00.692.933[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.00.692.936[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.00.692.939[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.00.692.941[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.00.692.944[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.00.692.947[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.00.692.950[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.00.692.952[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.00.692.955[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.00.692.959[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.00.692.962[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.00.692.965[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.00.692.968[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.00.692.970[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.00.692.973[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.00.692.976[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.00.692.979[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.00.692.982[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.00.692.984[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.00.692.987[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.00.692.991[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.00.692.995[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.00.692.998[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.00.693.001[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.00.693.007[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.00.693.010[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.00.693.013[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.00.693.015[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.00.693.018[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.00.693.021[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.00.693.024[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.00.693.028[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.00.693.031[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.00.693.033[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.00.693.036[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.00.693.039[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.00.693.042[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.00.693.045[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.00.693.048[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.00.693.051[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.00.693.054[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.00.693.057[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.00.693.061[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.00.693.063[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.00.693.066[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.00.693.069[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.00.693.072[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.00.693.075[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.00.693.078[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.00.693.081[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.00.693.084[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.00.693.087[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.00.693.090[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.00.693.093[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.00.693.097[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.00.693.100[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.00.693.102[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.00.693.105[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.00.693.108[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.00.693.111[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.00.693.114[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.00.693.117[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.00.693.120[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.00.693.123[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.00.693.126[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.00.693.130[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.00.693.133[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.00.693.136[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.00.693.139[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.00.693.142[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.00.693.145[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.00.693.148[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.00.693.151[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.00.693.154[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.00.693.158[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.00.693.161[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.00.693.165[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.00.693.171[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.00.693.174[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.00.693.177[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.00.693.180[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.00.693.183[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.00.693.186[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.00.693.189[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.00.693.192[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.00.693.195[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.00.693.198[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.00.693.202[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.00.693.205[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.00.693.208[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.00.693.211[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.00.693.214[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.00.693.217[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.00.693.220[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.00.693.223[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.00.693.226[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.00.693.229[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.00.693.232[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.00.693.236[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.00.693.239[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.00.693.242[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.00.693.245[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.00.693.248[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.00.693.251[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.00.693.253[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.00.693.256[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.00.693.259[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.00.693.262[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.00.693.265[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.00.693.269[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.00.693.272[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.00.693.275[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.00.693.278[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.00.693.281[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.00.693.284[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.00.693.287[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.00.693.290[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.00.693.293[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.00.693.295[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.00.693.298[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.00.693.302[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.00.693.305[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.00.693.308[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.00.693.311[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.00.693.317[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.00.693.320[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.00.693.323[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.00.693.327[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.00.693.330[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.00.693.333[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.00.693.340[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.00.693.343[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.00.693.347[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.00.693.350[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.00.693.353[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.00.693.356[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.00.693.359[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.00.693.363[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.00.693.366[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.00.693.369[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.00.693.372[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.00.693.375[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.00.693.378[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.00.693.382[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.00.693.385[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.00.693.388[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.00.693.391[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.00.693.394[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.00.693.397[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.00.693.401[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.00.693.404[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.00.693.407[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.00.693.410[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.00.693.413[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.00.693.417[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.00.693.421[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.00.693.424[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.00.693.428[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.00.693.431[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.00.693.435[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.00.693.438[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.00.693.441[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.00.693.444[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.00.693.447[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.00.693.450[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.00.693.454[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.00.693.457[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.00.693.460[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.00.693.463[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.00.693.466[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.00.693.469[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.00.693.472[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.00.693.475[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.00.693.478[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.00.693.481[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.00.693.484[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.00.693.488[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.00.693.491[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.00.693.494[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.00.693.498[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.00.693.503[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.00.693.506[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.00.693.509[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.00.693.516[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.00.693.519[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.00.693.523[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.00.693.526[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.00.693.530[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.00.693.533[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.00.693.537[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.00.693.540[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.00.693.545[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.00.693.549[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.00.693.552[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.00.693.560[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.00.693.564[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.00.693.567[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.00.693.571[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.00.693.575[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.00.693.578[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.00.693.582[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.00.693.586[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.00.693.589[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.00.693.596[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.00.694.631[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.00.694.706[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.00.694.707[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.00.694.707[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.00.694.708[0m [32mI [0mload_tensors:          CPU model buffer size =     0.00 MiB
[34m0.00.694.708[0m [32mI [0mload_tensors:        SYCL0 model buffer size =     0.00 MiB
[34m0.00.697.229[0m [32mI [0mllama_context: constructing llama_context
[34m0.00.697.231[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.00.697.231[0m [32mI [0mllama_context: n_ctx         = 4096
[34m0.00.697.231[0m [32mI [0mllama_context: n_ctx_seq     = 4096
[34m0.00.697.231[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.00.697.231[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.00.697.231[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.00.697.231[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.00.697.232[0m [32mI [0mllama_context: kv_unified    = false
[34m0.00.697.233[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.00.697.233[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.00.697.233[0m [32mI [0mllama_context: n_rs_seq      = 4
[34m0.00.697.233[0m [35mW llama_context: n_ctx_seq (4096) < n_ctx_train (262144) -- the full capacity of the model will not be utilized
[0m[34m0.00.697.239[0m [33mD set_abort_callback: call
[0m[34m0.00.697.280[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.00.697.302[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.00.697.302[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.00.697.302[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.00.697.302[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.00.697.305[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.00.697.306[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.00.697.306[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.00.697.306[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.00.697.307[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.00.697.307[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.00.697.307[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.00.697.307[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.00.697.308[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.00.697.308[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.00.697.308[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.00.697.308[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.00.697.309[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.00.697.309[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.00.697.309[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.00.697.309[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.00.697.310[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.00.697.310[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.00.697.310[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.00.697.310[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.00.697.311[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.00.697.311[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.00.697.311[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.00.697.311[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.00.697.311[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.00.697.311[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.00.697.311[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.00.697.311[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.00.697.312[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.00.697.312[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.00.697.315[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.00.697.315[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.00.697.316[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.00.697.316[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.00.697.316[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.00.697.316[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.00.697.317[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.00.697.317[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.00.697.317[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.00.697.317[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.00.697.317[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.00.697.317[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.00.697.317[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.00.697.318[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.00.697.318[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.00.697.318[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.00.697.318[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.00.697.318[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.00.697.319[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.00.697.319[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.00.697.319[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.00.697.319[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.00.697.320[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.00.697.320[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.00.697.320[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.00.697.320[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.00.697.321[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.00.697.321[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.00.697.321[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.00.697.321[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.00.697.321[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.00.697.323[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size =     0.00 MiB
[34m0.00.697.324[0m [32mI [0mllama_kv_cache: size =  256.00 MiB (  4096 cells,  16 layers,  1/1 seqs), K (f16):  128.00 MiB, V (f16):  128.00 MiB
[34m0.00.697.325[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.00.697.325[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.00.697.326[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.00.697.327[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.00.697.327[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.00.697.328[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.00.697.328[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.00.697.328[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.00.697.328[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.00.697.328[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.00.697.329[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.00.697.329[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.00.697.329[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.00.697.329[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.00.697.329[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.00.697.330[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.00.697.330[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.00.697.330[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.00.697.330[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.00.697.331[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.00.697.331[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.00.697.331[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.00.697.331[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.00.697.331[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.00.697.332[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.00.697.332[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.00.697.332[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.00.697.332[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.00.697.332[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.00.697.333[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.00.697.333[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.00.697.333[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.00.697.333[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.00.697.333[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.00.697.333[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.00.697.334[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.00.697.334[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.00.697.334[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.00.697.334[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.00.697.334[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.00.697.334[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.00.697.335[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.00.697.335[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.00.697.335[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.00.697.335[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.00.697.335[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.00.697.335[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.00.697.336[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.00.697.336[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.00.697.337[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.00.697.337[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.00.697.337[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.00.697.337[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.00.697.338[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.00.697.338[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.00.697.338[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.00.697.338[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.00.697.338[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.00.697.338[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.00.697.339[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.00.697.339[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.00.697.339[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.00.697.339[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.00.697.340[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.00.697.340[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.00.697.340[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.00.697.340[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.00.706.055[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   748.12 MiB
[34m0.00.706.060[0m [32mI [0mllama_memory_recurrent: size =  748.12 MiB (     1 cells,  65 layers,  1 seqs  4 rs_seq), R (f32):   28.12 MiB, S (f32):  720.00 MiB
[34m0.00.706.060[0m [33mD llama_context: enumerating backends
[0m[34m0.00.706.062[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.00.706.063[0m [32mI [0msched_reserve: reserving ...
[34m0.00.706.063[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.00.712.297[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.00.712.300[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.00.712.301[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.713.105[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.00.713.106[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.00.713.106[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.713.794[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.00.713.795[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.00.714.474[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.00.714.474[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.715.889[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.716.592[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.717.265[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   513.02 MiB
[34m0.00.717.267[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =    28.02 MiB
[34m0.00.717.267[0m [32mI [0msched_reserve: graph nodes  = 4904
[34m0.00.717.267[0m [32mI [0msched_reserve: graph splits = 2
[34m0.00.717.268[0m [32mI [0msched_reserve: reserve took 11.20 ms, sched copies = 1
[34m0.00.717.430[0m [32mI [0mcommon_memory_breakdown_print: | memory breakdown [MiB]                 | total    free     self   model   context   compute    unaccounted |
[34m0.00.717.430[0m [32mI [0mcommon_memory_breakdown_print: |   - SYCL0 (Intel(R) Graphics [0xe223]) | 32656 = 31759 + (17904 = 16386 +    1004 +     513) +      -17008 |
[34m0.00.717.431[0m [32mI [0mcommon_memory_breakdown_print: |   - Host                               |                    710 =   682 +       0 +      28                |
[34m0.00.741.908[0m [32mI [0mcommon_params_fit_impl: context size reduced from 262144 to 205312 -> need 3620 MiB less memory in total
[34m0.00.741.911[0m [32mI [0mcommon_params_fit_impl: entire model can be fit by reducing context
[34m0.00.741.912[0m [32mI [0mcommon_fit_params: successfully fit params to free device memory
[34m0.00.741.914[0m [32mI [0mcommon_fit_params: fitting params to free memory took 0.60 seconds
[34m0.00.772.681[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.772.699[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.772.702[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.772.702[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.772.703[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.772.705[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.772.706[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.772.706[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.772.706[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.772.707[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.772.707[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.772.707[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.772.708[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.772.708[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.772.709[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.772.709[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.772.709[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.772.710[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.772.715[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.772.715[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.772.715[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.772.715[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.772.716[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.772.716[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.772.716[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.772.717[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.772.718[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.772.719[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.772.719[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.772.719[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.772.719[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.772.720[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.772.720[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.772.720[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.772.720[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.772.721[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.772.721[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.772.721[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.772.721[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.772.722[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.789.695[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.794.092[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.810.713[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.810.714[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.810.715[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.810.715[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.810.715[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.810.717[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.810.717[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.810.717[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.810.718[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.810.718[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.810.718[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.810.719[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.810.720[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.810.720[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.810.720[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.810.720[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.810.720[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.810.721[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.810.722[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.810.724[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.810.779[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32508 MiB free
[34m0.00.873.767[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.00.886.712[0m [32mI [0mload: 0 unused tokens
[34m0.00.886.720[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.00.886.720[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.00.886.720[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.00.886.720[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.00.886.721[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.00.886.721[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.00.886.721[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.00.886.722[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.00.886.722[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.00.886.722[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.00.886.958[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.00.888.144[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.00.888.212[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.00.888.382[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.00.890.479[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.00.890.813[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.00.893.925[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.00.898.208[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.00.899.378[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.00.900.269[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.00.900.946[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.00.901.826[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.00.910.254[0m [32mI [0mload: printing all EOG tokens:
[34m0.00.910.255[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.00.910.256[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.00.910.256[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.00.910.256[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.00.910.256[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.00.910.622[0m [32mI [0mload: special tokens cache size = 33
[34m0.00.957.292[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.00.957.298[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.00.957.298[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.00.957.299[0m [32mI [0mprint_info: no_alloc              = 0
[34m0.00.957.299[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.00.957.299[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.00.957.299[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.00.957.299[0m [32mI [0mprint_info: n_layer               = 65
[34m0.00.957.302[0m [32mI [0mprint_info: n_head                = 24
[34m0.00.957.303[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.00.957.303[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.00.957.303[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.00.957.303[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.00.957.303[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.00.957.304[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.00.957.304[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.00.957.305[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.00.957.306[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.00.957.306[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.00.957.307[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.00.957.307[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.00.957.307[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.00.957.307[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.00.957.307[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.00.957.308[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.00.957.308[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.00.957.308[0m [32mI [0mprint_info: n_expert              = 0
[34m0.00.957.309[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.00.957.309[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.00.957.309[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.00.957.309[0m [32mI [0mprint_info: causal attn           = 1
[34m0.00.957.309[0m [32mI [0mprint_info: pooling type          = -1
[34m0.00.957.309[0m [32mI [0mprint_info: rope type             = 40
[34m0.00.957.309[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.00.957.310[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.00.957.310[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.00.957.310[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.00.957.311[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.00.957.311[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.00.957.311[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.00.957.311[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.00.957.311[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.00.957.311[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.00.957.311[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.00.957.311[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.00.957.312[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.00.957.314[0m [32mI [0mprint_info: model type            = 27B
[34m0.00.957.314[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.00.957.314[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.00.957.315[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.00.957.315[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.00.957.315[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.00.957.315[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.00.957.316[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.00.957.316[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.00.957.316[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.00.957.316[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.00.957.316[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.00.957.316[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.00.957.316[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.00.957.317[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.00.957.317[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.00.957.317[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.00.957.317[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.00.957.317[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.00.957.317[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.00.957.317[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.00.957.317[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.00.957.317[0m [32mI [0mprint_info: max token length      = 256
[34m0.00.957.318[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = true, direct_io = false)
[34m0.00.957.364[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.364[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.364[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.364[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.364[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.364[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.365[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.365[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.365[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.365[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.365[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.365[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.365[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.365[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.365[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.366[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.366[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.366[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.366[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.366[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.366[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.366[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.366[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.366[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.367[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.367[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.367[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.367[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.367[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.367[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.367[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.367[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.367[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.368[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.368[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.368[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.378[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.379[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.379[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.379[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.379[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.379[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.379[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.379[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.379[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.380[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.380[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.380[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.380[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.380[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.380[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.380[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.380[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.380[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.381[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.381[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.381[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.381[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.381[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.381[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.381[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.381[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.381[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.382[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.382[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.382[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.957.400[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.00.957.403[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.00.957.420[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.00.957.423[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.00.957.426[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.00.957.429[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.00.957.432[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.00.957.435[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.00.957.438[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.00.957.441[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.00.957.444[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.00.957.447[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.00.957.449[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.00.957.452[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.00.957.454[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.00.957.457[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.00.957.459[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.00.957.462[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.00.957.465[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.00.957.468[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.00.957.470[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.00.957.473[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.00.957.476[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.00.957.478[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.00.957.481[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.00.957.483[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.00.957.487[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.00.957.512[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.00.957.515[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.00.957.517[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.00.957.520[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.00.957.523[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.00.957.526[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.00.957.528[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.00.957.531[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.00.957.534[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.00.957.536[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.00.957.538[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.00.957.541[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.00.957.543[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.00.957.545[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.00.957.548[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.00.957.550[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.00.957.553[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.00.957.555[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.00.957.558[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.00.957.560[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.00.957.564[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.00.957.567[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.00.957.569[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.00.957.574[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.00.957.577[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.00.957.580[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.00.957.582[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.00.957.584[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.00.957.587[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.00.957.589[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.00.957.592[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.00.957.595[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.00.957.597[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.00.957.600[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.00.957.602[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.00.957.605[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.00.957.607[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.00.957.610[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.00.957.612[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.00.957.615[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.00.957.617[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.00.957.619[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.00.957.622[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.00.957.624[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.00.957.627[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.00.957.629[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.00.957.632[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.00.957.634[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.00.957.637[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.00.957.639[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.00.957.641[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.00.957.644[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.00.957.646[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.00.957.649[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.00.957.651[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.00.957.653[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.00.957.656[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.00.957.658[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.00.957.661[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.00.957.663[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.00.957.665[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.00.957.668[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.00.957.670[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.00.957.673[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.00.957.675[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.00.957.677[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.00.957.680[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.00.957.682[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.00.957.685[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.00.957.687[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.00.957.690[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.00.957.692[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.00.957.695[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.00.957.698[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.00.957.701[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.00.957.703[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.00.957.709[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.00.957.711[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.00.957.714[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.00.957.716[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.00.957.718[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.00.957.721[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.00.957.723[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.00.957.726[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.00.957.728[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.00.957.731[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.00.957.733[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.00.957.736[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.00.957.738[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.00.957.740[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.00.957.743[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.00.957.745[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.00.957.747[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.00.957.750[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.00.957.752[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.00.957.754[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.00.957.757[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.00.957.760[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.00.957.762[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.00.957.765[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.00.957.767[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.00.957.770[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.00.957.772[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.00.957.774[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.00.957.777[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.00.957.779[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.00.957.782[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.00.957.784[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.00.957.786[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.00.957.789[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.00.957.791[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.00.957.795[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.00.957.797[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.00.957.800[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.00.957.803[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.00.957.805[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.00.957.808[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.00.957.810[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.00.957.813[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.00.957.815[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.00.957.818[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.00.957.820[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.00.957.823[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.00.957.825[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.00.957.828[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.00.957.831[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.00.957.834[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.00.957.837[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.00.957.839[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.00.957.845[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.00.957.847[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.00.957.850[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.00.957.852[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.00.957.855[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.00.957.858[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.00.957.860[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.00.957.863[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.00.957.866[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.00.957.868[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.00.957.871[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.00.957.874[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.00.957.876[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.00.957.878[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.00.957.881[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.00.957.884[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.00.957.886[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.00.957.889[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.00.957.891[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.00.957.894[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.00.957.896[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.00.957.899[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.00.957.901[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.00.957.904[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.00.957.907[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.00.957.909[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.00.957.912[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.00.957.914[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.00.957.917[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.00.957.919[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.00.957.922[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.00.957.924[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.00.957.926[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.00.957.929[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.00.957.931[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.00.957.934[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.00.957.937[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.00.957.939[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.00.957.942[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.00.957.945[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.00.957.947[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.00.957.949[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.00.957.952[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.00.957.954[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.00.957.957[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.00.957.959[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.00.957.962[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.00.957.964[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.00.957.967[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.00.957.969[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.00.957.973[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.00.957.975[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.00.957.978[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.00.957.983[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.00.957.985[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.00.957.988[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.00.957.991[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.00.957.993[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.00.957.995[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.00.957.998[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.00.958.001[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.00.958.003[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.00.958.006[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.00.958.009[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.00.958.011[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.00.958.014[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.00.958.016[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.00.958.019[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.00.958.021[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.00.958.024[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.00.958.026[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.00.958.028[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.00.958.031[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.00.958.034[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.00.958.036[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.00.958.039[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.00.958.042[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.00.958.044[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.00.958.047[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.00.958.049[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.00.958.052[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.00.958.054[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.00.958.057[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.00.958.059[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.00.958.062[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.00.958.064[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.00.958.066[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.00.958.069[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.00.958.071[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.00.958.074[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.00.958.076[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.00.958.079[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.00.958.082[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.00.958.084[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.00.958.086[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.00.958.089[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.00.958.092[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.00.958.094[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.00.958.097[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.00.958.100[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.00.958.102[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.00.958.105[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.00.958.108[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.00.958.111[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.00.958.114[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.00.958.116[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.00.958.122[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.00.958.124[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.00.958.127[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.00.958.129[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.00.958.132[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.00.958.134[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.00.958.137[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.00.958.139[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.00.958.142[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.00.958.144[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.00.958.147[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.00.958.149[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.00.958.152[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.00.958.154[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.00.958.157[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.00.958.159[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.00.958.162[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.00.958.164[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.00.958.167[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.00.958.169[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.00.958.172[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.00.958.174[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.00.958.177[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.00.958.179[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.00.958.182[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.00.958.184[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.00.958.187[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.00.958.189[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.00.958.192[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.00.958.194[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.00.958.197[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.00.958.199[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.00.958.202[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.00.958.204[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.00.958.207[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.00.958.209[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.00.958.212[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.00.958.214[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.00.958.217[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.00.958.219[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.00.958.222[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.00.958.224[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.00.958.226[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.00.958.229[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.00.958.231[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.00.958.234[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.00.958.236[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.00.958.239[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.00.958.241[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.00.958.244[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.00.958.247[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.00.958.250[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.00.958.252[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.00.958.258[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.00.958.260[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.00.958.263[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.00.958.265[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.00.958.267[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.00.958.270[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.00.958.272[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.00.958.275[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.00.958.277[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.00.958.280[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.00.958.283[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.00.958.286[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.00.958.288[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.00.958.290[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.00.958.293[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.00.958.296[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.00.958.298[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.00.958.301[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.00.958.303[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.00.958.305[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.00.958.308[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.00.958.311[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.00.958.319[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.00.958.321[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.00.958.324[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.00.958.326[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.00.958.329[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.00.958.331[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.00.958.334[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.00.958.337[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.00.958.339[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.00.958.342[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.00.958.344[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.00.958.347[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.00.958.350[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.00.958.352[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.00.958.355[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.00.958.358[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.00.958.360[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.00.958.363[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.00.958.366[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.00.958.368[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.00.958.371[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.00.958.374[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.00.958.376[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.00.958.379[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.00.958.381[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.00.958.384[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.00.958.386[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.00.958.389[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.00.958.393[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.00.958.395[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.00.958.398[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.00.958.403[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.00.958.406[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.00.958.409[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.00.958.411[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.00.958.414[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.00.958.417[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.00.958.419[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.00.958.422[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.00.958.425[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.00.958.427[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.00.958.431[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.00.958.434[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.00.958.436[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.00.958.439[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.00.958.441[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.00.958.444[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.00.958.447[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.00.958.449[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.00.958.451[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.00.958.454[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.00.958.457[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.00.958.459[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.00.958.462[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.00.958.464[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.00.958.467[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.00.958.470[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.00.958.472[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.00.958.475[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.00.958.477[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.00.958.480[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.00.958.483[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.00.958.486[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.00.958.488[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.00.958.491[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.00.958.494[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.00.958.496[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.00.958.499[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.00.958.502[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.00.958.504[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.00.958.507[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.00.958.510[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.00.958.512[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.00.958.515[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.00.958.518[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.00.958.520[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.00.958.523[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.00.958.525[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.00.958.528[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.00.958.531[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.00.958.533[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.00.958.537[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.00.958.540[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.00.958.542[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.00.958.548[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.00.958.551[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.00.958.553[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.00.958.556[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.00.958.559[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.00.958.561[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.00.958.564[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.00.958.567[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.00.958.569[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.00.958.572[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.00.958.575[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.00.958.578[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.00.958.580[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.00.958.583[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.00.958.585[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.00.958.588[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.00.958.591[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.00.958.593[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.00.958.596[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.00.958.599[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.00.958.601[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.00.958.604[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.00.958.607[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.00.958.609[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.00.958.612[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.00.958.615[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.00.958.617[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.00.958.620[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.00.958.622[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.00.958.625[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.00.958.628[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.00.958.630[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.00.958.633[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.00.958.635[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.00.958.638[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.00.958.641[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.00.958.644[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.00.958.646[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.00.958.649[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.00.958.652[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.00.958.654[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.00.958.657[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.00.958.660[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.00.958.662[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.00.958.665[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.00.958.667[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.00.958.670[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.00.958.673[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.00.958.675[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.00.958.678[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.00.958.682[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.00.958.684[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.00.958.687[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.00.958.693[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.00.958.695[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.00.958.698[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.00.958.701[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.00.958.703[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.00.958.706[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.00.958.709[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.00.958.711[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.00.958.714[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.00.958.717[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.00.958.719[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.00.958.722[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.00.958.725[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.00.958.727[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.00.958.730[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.00.958.732[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.00.958.735[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.00.958.737[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.00.958.740[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.00.958.743[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.00.958.745[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.00.958.748[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.00.958.751[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.00.958.753[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.00.958.756[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.00.958.758[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.00.958.761[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.00.958.763[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.00.958.766[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.00.958.769[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.00.958.771[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.00.958.774[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.00.958.776[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.00.958.779[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.00.958.781[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.00.958.785[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.00.958.787[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.00.958.790[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.00.958.793[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.00.958.795[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.00.958.798[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.00.958.801[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.00.958.804[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.00.958.806[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.00.958.809[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.00.958.812[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.00.958.814[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.00.958.817[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.00.958.820[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.00.958.823[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.00.958.827[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.00.958.829[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.00.958.832[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.00.958.838[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.00.958.841[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.00.958.844[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.00.958.847[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.00.958.849[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.00.958.852[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.00.958.855[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.00.958.858[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.00.958.860[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.00.958.863[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.00.958.866[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.00.958.869[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.00.958.872[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.00.958.874[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.00.958.877[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.00.958.880[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.00.958.883[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.00.958.885[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.00.958.888[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.00.958.891[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.00.958.894[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.00.958.896[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.00.958.899[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.00.958.902[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.00.958.905[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.00.958.908[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.00.958.910[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.00.958.914[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.00.958.917[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.00.958.919[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.00.958.922[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.00.958.925[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.00.958.928[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.00.958.930[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.00.958.933[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.00.958.936[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.00.958.939[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.00.958.942[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.00.958.945[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.00.958.948[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.00.958.950[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.00.958.953[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.00.958.956[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.00.958.959[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.00.958.961[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.00.958.964[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.00.958.967[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.00.958.970[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.00.958.972[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.00.958.975[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.00.958.979[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.00.958.982[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.00.958.985[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.00.958.991[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.00.958.994[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.00.958.997[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.00.958.999[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.00.959.002[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.00.959.005[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.00.959.008[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.00.959.011[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.00.959.013[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.00.959.016[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.00.959.020[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.00.959.023[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.00.959.025[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.00.959.028[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.00.959.031[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.00.959.034[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.00.959.036[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.00.959.039[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.00.959.042[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.00.959.045[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.00.959.048[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.00.959.050[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.00.959.053[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.00.959.056[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.00.959.059[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.00.959.062[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.00.959.065[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.00.959.068[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.00.959.070[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.00.959.073[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.00.959.076[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.00.959.078[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.00.959.081[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.00.959.084[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.00.959.087[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.00.959.089[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.00.959.092[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.00.959.095[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.00.959.098[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.00.959.100[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.00.959.103[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.00.959.106[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.00.959.109[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.00.959.111[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.00.959.114[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.00.959.117[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.00.959.119[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.00.959.122[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.00.959.125[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.00.959.128[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.00.959.131[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.00.959.134[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.00.959.137[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.00.959.143[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.00.959.146[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.00.959.149[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.00.959.152[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.00.959.154[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.00.959.157[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.00.959.160[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.00.959.163[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.00.959.166[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.00.959.169[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.00.959.171[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.00.959.174[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.00.959.177[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.00.959.180[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.00.959.182[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.00.959.185[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.00.959.188[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.00.959.191[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.00.959.193[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.00.959.196[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.00.959.199[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.00.959.202[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.00.959.204[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.00.959.207[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.00.959.210[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.00.959.213[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.00.959.215[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.00.959.218[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.00.959.221[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.00.959.224[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.00.959.226[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.00.959.229[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.00.959.232[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.00.959.235[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.00.959.237[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.00.959.240[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.00.959.243[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.00.959.246[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.00.959.249[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.00.959.251[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.00.959.254[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.00.959.257[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.00.959.259[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.00.959.262[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.00.959.265[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.00.959.268[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.00.959.270[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.00.959.273[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.00.959.276[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.00.959.279[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.00.959.283[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.00.959.285[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.00.959.288[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.00.959.294[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.00.959.297[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.00.959.300[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.00.959.303[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.00.959.305[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.00.959.308[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.00.959.311[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.00.959.316[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.00.959.319[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.00.959.322[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.00.959.325[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.00.959.327[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.00.959.330[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.00.959.333[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.00.959.336[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.00.959.339[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.00.959.342[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.00.959.345[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.00.959.348[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.00.959.350[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.00.959.353[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.00.959.357[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.00.959.360[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.00.959.363[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.00.959.366[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.00.959.369[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.00.959.372[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.00.959.375[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.00.959.378[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.00.959.381[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.00.959.384[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.00.959.387[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.00.959.390[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.00.959.393[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.00.959.396[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.00.959.400[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.00.959.403[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.00.959.406[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.00.959.409[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.00.959.412[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.00.959.415[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.00.959.418[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.00.959.422[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.00.959.425[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.00.959.428[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.00.959.431[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.00.959.433[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.00.959.436[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.00.959.439[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.00.959.443[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.00.959.447[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.00.959.450[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.00.959.452[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.00.959.459[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.00.959.462[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.00.959.465[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.00.959.468[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.00.959.470[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.00.959.473[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.00.959.476[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.00.959.479[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.00.959.482[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.00.959.485[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.00.959.488[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.00.959.491[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.00.959.494[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.00.959.497[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.00.959.499[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.00.959.502[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.00.959.505[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.00.959.508[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.00.959.511[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.00.959.514[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.00.959.517[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.00.959.520[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.00.959.523[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.00.959.526[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.00.959.529[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.00.959.532[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.00.959.534[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.00.959.537[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.00.959.540[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.00.959.543[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.00.959.546[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.00.959.549[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.00.959.552[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.00.959.555[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.00.959.558[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.00.959.561[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.00.959.564[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.00.959.567[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.00.959.570[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.00.959.573[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.00.959.575[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.00.959.578[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.00.959.581[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.00.959.584[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.00.959.587[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.00.959.590[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.00.959.593[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.00.959.596[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.00.959.599[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.00.959.602[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.00.959.606[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.00.959.609[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.00.959.611[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.00.959.618[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.00.959.621[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.00.959.624[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.00.959.627[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.00.959.630[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.00.959.632[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.00.959.635[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.00.959.638[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.00.959.641[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.00.959.644[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.00.959.647[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.00.959.650[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.00.959.653[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.00.959.655[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.00.959.658[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.00.959.661[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.00.959.664[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.00.959.667[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.00.959.670[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.00.959.673[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.00.959.676[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.00.959.679[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.00.959.682[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.00.959.685[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.00.959.688[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.00.959.691[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.00.959.694[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.00.959.697[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.00.959.700[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.00.959.703[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.00.959.706[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.00.959.709[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.00.959.711[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.00.959.714[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.00.959.717[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.00.959.720[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.00.959.724[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.00.959.727[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.00.959.730[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.00.959.733[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.00.959.736[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.00.959.739[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.00.959.742[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.00.959.745[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.00.959.748[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.00.959.751[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.00.959.754[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.00.959.757[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.00.959.760[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.00.959.764[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.00.959.768[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.00.959.771[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.00.959.775[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.00.959.782[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.00.959.785[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.00.959.788[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.00.959.791[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.00.959.794[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.00.959.798[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.00.959.801[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.00.959.805[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.00.959.810[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.00.959.813[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.00.959.816[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.00.959.824[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.00.959.827[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.00.959.831[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.00.959.834[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.00.959.837[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.00.959.841[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.00.959.845[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.00.959.848[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.00.959.852[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.00.959.859[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.00.960.889[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.04.293.785[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.04.293.788[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.04.293.788[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.04.293.791[0m [32mI [0mload_tensors:   CPU_Mapped model buffer size =   682.03 MiB
[34m0.04.293.792[0m [32mI [0mload_tensors:        SYCL0 model buffer size = 16386.94 MiB
.............................................................................................
[34m0.10.131.560[0m [32mI [0mcommon_init_result: added <|endoftext|> logit bias = -inf
[34m0.10.131.561[0m [32mI [0mcommon_init_result: added <|im_end|> logit bias = -inf
[34m0.10.131.562[0m [32mI [0mcommon_init_result: added <|fim_pad|> logit bias = -inf
[34m0.10.131.562[0m [32mI [0mcommon_init_result: added <|repo_name|> logit bias = -inf
[34m0.10.131.562[0m [32mI [0mcommon_init_result: added <|file_sep|> logit bias = -inf
[34m0.10.131.607[0m [32mI [0mllama_context: constructing llama_context
[34m0.10.131.608[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.10.131.608[0m [32mI [0mllama_context: n_ctx         = 205312
[34m0.10.131.608[0m [32mI [0mllama_context: n_ctx_seq     = 205312
[34m0.10.131.609[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.10.131.609[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.10.131.609[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.10.131.609[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.10.131.609[0m [32mI [0mllama_context: kv_unified    = false
[34m0.10.131.611[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.10.131.612[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.10.131.612[0m [32mI [0mllama_context: n_rs_seq      = 4
[34m0.10.131.612[0m [35mW llama_context: n_ctx_seq (205312) < n_ctx_train (262144) -- the full capacity of the model will not be utilized
[0m[34m0.10.131.619[0m [33mD set_abort_callback: call
[0m[34m0.10.131.656[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.10.132.584[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.10.132.585[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.10.132.585[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.10.132.587[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.10.132.591[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.10.132.591[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.10.132.591[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.10.132.592[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.10.132.592[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.10.132.592[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.10.132.593[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.10.132.593[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.10.132.594[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.10.132.594[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.10.132.595[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.10.132.595[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.10.132.595[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.10.132.595[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.10.132.595[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.10.132.596[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.10.132.596[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.10.132.596[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.10.132.596[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.10.132.596[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.10.132.597[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.10.132.597[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.10.132.597[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.10.132.597[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.10.132.597[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.10.132.597[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.10.132.597[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.10.132.598[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.10.132.599[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.10.132.599[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.10.132.599[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.10.132.599[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.10.132.599[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.10.132.600[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.10.132.600[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.10.132.600[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.10.132.600[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.10.132.600[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.10.132.600[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.10.132.600[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.10.132.601[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.10.132.601[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.10.132.601[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.10.132.601[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.10.132.601[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.10.132.601[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.10.132.601[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.10.132.601[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.10.132.602[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.10.132.602[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.10.132.602[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.10.132.602[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.10.132.603[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.10.132.604[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.10.132.604[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.10.132.604[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.10.132.604[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.10.132.604[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.10.132.604[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.10.132.604[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.10.132.605[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.10.134.970[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size = 12832.00 MiB
[34m0.10.226.034[0m [32mI [0mllama_kv_cache: size = 12832.00 MiB (205312 cells,  16 layers,  1/1 seqs), K (f16): 6416.00 MiB, V (f16): 6416.00 MiB
[34m0.10.226.036[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.10.226.036[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.10.226.039[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.10.226.041[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.10.226.041[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.10.226.042[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.10.226.042[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.10.226.042[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.10.226.042[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.10.226.043[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.10.226.043[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.10.226.043[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.10.226.043[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.10.226.044[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.10.226.044[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.10.226.044[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.10.226.044[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.10.226.044[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.10.226.044[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.10.226.045[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.10.226.045[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.10.226.045[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.10.226.045[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.10.226.046[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.10.226.046[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.10.226.046[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.10.226.046[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.10.226.046[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.10.226.046[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.10.226.047[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.10.226.047[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.10.226.047[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.10.226.047[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.10.226.047[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.10.226.048[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.10.226.048[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.10.226.048[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.10.226.048[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.10.226.048[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.10.226.048[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.10.226.049[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.10.226.049[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.10.226.049[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.10.226.049[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.10.226.049[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.10.226.050[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.10.226.050[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.10.226.050[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.10.226.050[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.10.226.050[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.10.226.050[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.10.226.051[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.10.226.051[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.10.226.051[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.10.226.051[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.10.226.051[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.10.226.051[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.10.226.052[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.10.226.052[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.10.226.052[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.10.226.052[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.10.226.052[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.10.226.052[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.10.226.053[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.10.226.053[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.10.226.053[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.10.226.053[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.10.231.656[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   748.12 MiB
[34m0.10.231.660[0m [32mI [0mllama_memory_recurrent: size =  748.12 MiB (     1 cells,  65 layers,  1 seqs  4 rs_seq), R (f32):   28.12 MiB, S (f32):  720.00 MiB
[34m0.10.231.661[0m [33mD llama_context: enumerating backends
[0m[34m0.10.231.663[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.10.231.664[0m [32mI [0msched_reserve: reserving ...
[34m0.10.231.664[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.10.233.594[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.10.233.597[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.10.233.598[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.10.234.324[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.10.234.324[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.10.234.325[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.10.234.955[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.10.234.956[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.10.235.579[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.10.235.580[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.10.236.800[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.10.237.776[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.10.238.749[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   657.52 MiB
[34m0.10.238.751[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   421.02 MiB
[34m0.10.238.751[0m [32mI [0msched_reserve: graph nodes  = 4904
[34m0.10.238.751[0m [32mI [0msched_reserve: graph splits = 2
[34m0.10.238.751[0m [32mI [0msched_reserve: reserve took 7.09 ms, sched copies = 1
[34m0.10.238.837[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.10.238.838[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.10.238.838[0m [32mI [0mcommon_init_from_params: warming up the model with an empty run - please wait ... (--no-warmup to disable)
[34m0.10.238.839[0m [33mD set_warmup: value = 1
[0m[34m0.10.238.874[0m [32mI [0m[MTP-DIAG] [??] graph REBUILD (ubatch.n_tokens=2, n_outputs=1)
[34m0.10.239.255[0m [32mI [0m[MTP-DIAG] [??] graph build time: 0.378 ms
[34m0.10.239.741[0m [32mI [0m[MTP-DIAG] [??] graph alloc time: 0.484 ms
[34m0.10.239.757[0m [32mI [0m[MTP-DIAG] [??] graph set inputs time: 0.015 ms, reused=0
[34m0.10.246.447[0m [32mI [0m[MTP-DIAG] SYCL graph_compute: use_sycl_graph=0, g_ggml_sycl_disable_graph=1
[34m0.10.456.237[0m [32mI [0m[MTP-DIAG] [??] graph compute time: 216.474 ms
[34m0.10.624.950[0m [33mD set_warmup: value = 0
[0m[34m0.10.624.962[0m [32mI [0msrv    load_model: creating MTP draft context against the target model '/home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf'
[34m0.10.624.974[0m [32mI [0mllama_context: constructing llama_context
[34m0.10.624.975[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.10.624.975[0m [32mI [0mllama_context: n_ctx         = 262144
[34m0.10.624.975[0m [32mI [0mllama_context: n_ctx_seq     = 262144
[34m0.10.624.975[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.10.624.975[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.10.624.975[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.10.624.975[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.10.624.976[0m [32mI [0mllama_context: kv_unified    = false
[34m0.10.624.977[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.10.624.977[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.10.624.977[0m [32mI [0mllama_context: n_rs_seq      = 0
[34m0.10.624.983[0m [33mD set_abort_callback: call
[0m[34m0.10.625.020[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.10.627.403[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.10.627.405[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.10.627.405[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.10.627.405[0m [33mD llama_kv_cache: layer   3: filtered
[0m[34m0.10.627.405[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.10.627.405[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.10.627.405[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.10.627.405[0m [33mD llama_kv_cache: layer   7: filtered
[0m[34m0.10.627.405[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.10.627.405[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.10.627.405[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.10.627.405[0m [33mD llama_kv_cache: layer  11: filtered
[0m[34m0.10.627.406[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.10.627.406[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.10.627.406[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.10.627.406[0m [33mD llama_kv_cache: layer  15: filtered
[0m[34m0.10.627.406[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.10.627.406[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.10.627.406[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.10.627.406[0m [33mD llama_kv_cache: layer  19: filtered
[0m[34m0.10.627.406[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.10.627.406[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.10.627.406[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.10.627.406[0m [33mD llama_kv_cache: layer  23: filtered
[0m[34m0.10.627.407[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.10.627.407[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.10.627.407[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.10.627.407[0m [33mD llama_kv_cache: layer  27: filtered
[0m[34m0.10.627.407[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.10.627.407[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.10.627.407[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.10.627.407[0m [33mD llama_kv_cache: layer  31: filtered
[0m[34m0.10.627.407[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.10.627.407[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.10.627.407[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.10.627.407[0m [33mD llama_kv_cache: layer  35: filtered
[0m[34m0.10.627.408[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.10.627.408[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.10.627.408[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.10.627.408[0m [33mD llama_kv_cache: layer  39: filtered
[0m[34m0.10.627.408[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.10.627.408[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.10.627.408[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.10.627.408[0m [33mD llama_kv_cache: layer  43: filtered
[0m[34m0.10.627.408[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.10.627.408[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.10.627.408[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.10.627.408[0m [33mD llama_kv_cache: layer  47: filtered
[0m[34m0.10.627.409[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.10.627.409[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.10.627.409[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.10.627.409[0m [33mD llama_kv_cache: layer  51: filtered
[0m[34m0.10.627.409[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.10.627.409[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.10.627.409[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.10.627.409[0m [33mD llama_kv_cache: layer  55: filtered
[0m[34m0.10.627.409[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.10.627.409[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.10.627.409[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.10.627.409[0m [33mD llama_kv_cache: layer  59: filtered
[0m[34m0.10.627.409[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.10.627.410[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.10.627.410[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.10.627.410[0m [33mD llama_kv_cache: layer  63: filtered
[0m[34m0.10.627.411[0m [33mD llama_kv_cache: layer  64: dev = SYCL0
[0m[34m0.10.627.590[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size =  1024.00 MiB
[34m0.10.635.082[0m [32mI [0mllama_kv_cache: size = 1024.00 MiB (262144 cells,   1 layers,  1/1 seqs), K (f16):  512.00 MiB, V (f16):  512.00 MiB
[34m0.10.635.083[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.10.635.083[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.10.635.084[0m [33mD llama_context: enumerating backends
[0m[34m0.10.635.085[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.10.635.086[0m [32mI [0msched_reserve: reserving ...
[34m0.10.635.086[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.10.640.578[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.10.640.580[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.10.640.581[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.10.640.651[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.10.640.651[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.10.640.652[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.10.640.700[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.10.640.701[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.10.640.734[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.10.640.735[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.10.640.953[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.10.641.003[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.10.641.044[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   824.02 MiB
[34m0.10.641.045[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   532.02 MiB
[34m0.10.641.045[0m [32mI [0msched_reserve: graph nodes  = 51
[34m0.10.641.045[0m [32mI [0msched_reserve: graph splits = 2
[34m0.10.641.046[0m [32mI [0msched_reserve: reserve took 5.96 ms, sched copies = 1
[34m0.10.650.417[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=2, n_outputs=1)
[34m0.10.650.431[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.011 ms
[34m0.10.650.443[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.012 ms
[34m0.10.650.454[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.011 ms, reused=0
[34m0.10.650.817[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.362 ms
[34m0.10.656.176[0m [32mI [0msrv    load_model: initializing slots, n_slots = 1
[34m0.10.666.930[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 1)
[34m0.10.666.935[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.004 ms, reused=1
[34m0.10.674.960[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 8.023 ms
[34m0.10.823.940[0m [32mI [0mcommon_context_can_seq_rm: the context supports bounded partial sequence removal
[34m0.10.834.952[0m [32mI [0mcommon_speculative_impl_draft_mtp: adding speculative implementation 'draft-mtp'
[34m0.10.834.954[0m [32mI [0mcommon_speculative_impl_draft_mtp: - n_max=4, n_min=0, p_min=0.00, n_embd=5120, backend_sampling=1
[34m0.10.834.954[0m [32mI [0mcommon_speculative_impl_draft_mtp: - gpu_layers=-1, cache_k=f16, cache_v=f16, ctx_tgt=yes, ctx_dft=yes, devices=[default]
[34m0.10.835.007[0m [33mD set_sampler: seq_id = 0, sampler = 0x40852e10
[0m[34m0.10.835.025[0m [35mW llama_sampler_backend_support: device 'SYCL0' does not have support for op GET_ROWS needed for sampler 'top-k'
[0m[34m0.10.835.028[0m [33mD set_embeddings_pre_norm: value = 1, masked = 0
[0m[34m0.10.835.028[0m [33mD set_embeddings_pre_norm: value = 1, masked = 1
[0m[34m0.10.835.034[0m [32mI [0msrv    load_model: speculative decoding context initialized
[34m0.10.835.034[0m [32mI [0mslot   load_model: id  0 | task -1 | new slot, n_ctx = 205312
[34m0.10.835.035[0m [33mD slot        reset: id  0 | task -1 | 
[0m[34m0.10.835.079[0m [32mI [0msrv    load_model: prompt cache is enabled, size limit: 8192 MiB
[34m0.10.835.081[0m [32mI [0msrv    load_model: use `--cache-ram 0` to disable the prompt cache
[34m0.10.835.081[0m [32mI [0msrv    load_model: for more info see https://github.com/ggml-org/llama.cpp/pull/16391
[34m0.10.835.129[0m [35mW srv          init: --cache-idle-slots requires --kv-unified, disabling
[0m[34m0.10.837.400[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.10.837.403[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.10.837.403[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.10.838.879[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.10.840.117[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.10.841.750[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.10.842.558[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.10.845.492[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.10.846.300[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.10.846.301[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.10.846.301[0m [33mD reasoning_start: '<think>
'
[0m[34m0.10.846.301[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.10.846.301[0m [33mD content_mode: PLAIN
[0m[34m0.10.846.301[0m [33mD content_start: ''
[0m[34m0.10.846.302[0m [33mD content_end: ''
[0m[34m0.10.846.302[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.10.846.302[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.10.846.302[0m [33mD supports_tools: true
[0m[34m0.10.846.302[0m [33mD supports_parallel_calls: true
[0m[34m0.10.846.302[0m [33mD tool_section_start: ''
[0m[34m0.10.846.302[0m [33mD tool_section_end: ''
[0m[34m0.10.846.302[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.10.846.302[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.10.846.303[0m [33mD func_name_prefix: '<function='
[0m[34m0.10.846.303[0m [33mD func_name_suffix: '>
'
[0m[34m0.10.846.303[0m [33mD func_close: '</function>
'
[0m[34m0.10.846.303[0m [33mD call_id_prefix: ''
[0m[34m0.10.846.303[0m [33mD call_id_suffix: ''
[0m[34m0.10.846.303[0m [33mD call_id_pos: 'NONE'
[0m[34m0.10.846.303[0m [33mD args_start: ''
[0m[34m0.10.846.303[0m [33mD args_end: ''
[0m[34m0.10.846.303[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.10.846.303[0m [33mD arg_name_suffix: '>
'
[0m[34m0.10.846.303[0m [33mD arg_value_prefix: ''
[0m[34m0.10.846.304[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.10.846.304[0m [33mD name_field: 'name'
[0m[34m0.10.846.304[0m [33mD args_field: 'arguments'
[0m[34m0.10.846.304[0m [33mD id_field: ''
[0m[34m0.10.846.304[0m [33mD gen_id_field: ''
[0m[34m0.10.846.304[0m [33mD parameter_order: ''
[0m[34m0.10.846.304[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.10.847.385[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Epsilon, Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.10.847.389[0m [32mI [0minit: chat template, example_format: '<|im_start|>system
You are a helpful assistant<|im_end|>
<|im_start|>user
Hello<|im_end|>
<|im_start|>assistant
Hi there<|im_end|>
<|im_start|>user
How are you?<|im_end|>
<|im_start|>assistant
<think>
'
[34m0.10.847.406[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.10.847.406[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.10.847.406[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.10.848.846[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.10.850.072[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.10.851.702[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.10.852.514[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.10.855.434[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.10.856.238[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.10.856.239[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.10.856.239[0m [33mD reasoning_start: '<think>
'
[0m[34m0.10.856.239[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.10.856.240[0m [33mD content_mode: PLAIN
[0m[34m0.10.856.240[0m [33mD content_start: ''
[0m[34m0.10.856.240[0m [33mD content_end: ''
[0m[34m0.10.856.240[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.10.856.240[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.10.856.240[0m [33mD supports_tools: true
[0m[34m0.10.856.240[0m [33mD supports_parallel_calls: true
[0m[34m0.10.856.240[0m [33mD tool_section_start: ''
[0m[34m0.10.856.240[0m [33mD tool_section_end: ''
[0m[34m0.10.856.240[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.10.856.241[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.10.856.241[0m [33mD func_name_prefix: '<function='
[0m[34m0.10.856.241[0m [33mD func_name_suffix: '>
'
[0m[34m0.10.856.241[0m [33mD func_close: '</function>
'
[0m[34m0.10.856.241[0m [33mD call_id_prefix: ''
[0m[34m0.10.856.241[0m [33mD call_id_suffix: ''
[0m[34m0.10.856.241[0m [33mD call_id_pos: 'NONE'
[0m[34m0.10.856.241[0m [33mD args_start: ''
[0m[34m0.10.856.241[0m [33mD args_end: ''
[0m[34m0.10.856.241[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.10.856.241[0m [33mD arg_name_suffix: '>
'
[0m[34m0.10.856.241[0m [33mD arg_value_prefix: ''
[0m[34m0.10.856.241[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.10.856.242[0m [33mD name_field: 'name'
[0m[34m0.10.856.242[0m [33mD args_field: 'arguments'
[0m[34m0.10.856.242[0m [33mD id_field: ''
[0m[34m0.10.856.242[0m [33mD gen_id_field: ''
[0m[34m0.10.856.242[0m [33mD parameter_order: ''
[0m[34m0.10.856.242[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.10.856.790[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.10.856.793[0m [32mI [0msrv          init: init: chat template, thinking = 1
[34m0.10.857.032[0m [33mD que    start_loop: processing new tasks
[0m[34m0.10.857.036[0m [33mD que    start_loop: update slots
[0m[34m0.10.857.243[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.10.857.244[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.10.857.244[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.10.858.736[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.10.859.972[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.10.861.613[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.10.862.427[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.10.865.372[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.10.866.186[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.10.866.188[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.10.866.188[0m [33mD reasoning_start: '<think>
'
[0m[34m0.10.866.188[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.10.866.188[0m [33mD content_mode: PLAIN
[0m[34m0.10.866.188[0m [33mD content_start: ''
[0m[34m0.10.866.188[0m [33mD content_end: ''
[0m[34m0.10.866.188[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.10.866.189[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.10.866.189[0m [33mD supports_tools: true
[0m[34m0.10.866.189[0m [33mD supports_parallel_calls: true
[0m[34m0.10.866.189[0m [33mD tool_section_start: ''
[0m[34m0.10.866.189[0m [33mD tool_section_end: ''
[0m[34m0.10.866.189[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.10.866.189[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.10.866.189[0m [33mD func_name_prefix: '<function='
[0m[34m0.10.866.189[0m [33mD func_name_suffix: '>
'
[0m[34m0.10.866.189[0m [33mD func_close: '</function>
'
[0m[34m0.10.866.190[0m [33mD call_id_prefix: ''
[0m[34m0.10.866.190[0m [33mD call_id_suffix: ''
[0m[34m0.10.866.190[0m [33mD call_id_pos: 'NONE'
[0m[34m0.10.866.190[0m [33mD args_start: ''
[0m[34m0.10.866.190[0m [33mD args_end: ''
[0m[34m0.10.866.190[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.10.866.190[0m [33mD arg_name_suffix: '>
'
[0m[34m0.10.866.190[0m [33mD arg_value_prefix: ''
[0m[34m0.10.866.190[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.10.866.190[0m [33mD name_field: 'name'
[0m[34m0.10.866.190[0m [33mD args_field: 'arguments'
[0m[34m0.10.866.190[0m [33mD id_field: ''
[0m[34m0.10.866.191[0m [33mD gen_id_field: ''
[0m[34m0.10.866.191[0m [33mD parameter_order: ''
[0m[34m0.10.866.191[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.10.866.737[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.10.866.754[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.10.866.754[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.10.866.754[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.10.868.222[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.10.869.502[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.10.871.181[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.10.872.028[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.10.875.096[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.10.875.910[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.10.875.911[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.10.875.911[0m [33mD reasoning_start: '<think>
'
[0m[34m0.10.875.911[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.10.875.911[0m [33mD content_mode: PLAIN
[0m[34m0.10.875.911[0m [33mD content_start: ''
[0m[34m0.10.875.911[0m [33mD content_end: ''
[0m[34m0.10.875.911[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.10.875.912[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.10.875.912[0m [33mD supports_tools: true
[0m[34m0.10.875.912[0m [33mD supports_parallel_calls: true
[0m[34m0.10.875.912[0m [33mD tool_section_start: ''
[0m[34m0.10.875.912[0m [33mD tool_section_end: ''
[0m[34m0.10.875.912[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.10.875.912[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.10.875.912[0m [33mD func_name_prefix: '<function='
[0m[34m0.10.875.912[0m [33mD func_name_suffix: '>
'
[0m[34m0.10.875.912[0m [33mD func_close: '</function>
'
[0m[34m0.10.875.912[0m [33mD call_id_prefix: ''
[0m[34m0.10.875.912[0m [33mD call_id_suffix: ''
[0m[34m0.10.875.913[0m [33mD call_id_pos: 'NONE'
[0m[34m0.10.875.913[0m [33mD args_start: ''
[0m[34m0.10.875.913[0m [33mD args_end: ''
[0m[34m0.10.875.913[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.10.875.913[0m [33mD arg_name_suffix: '>
'
[0m[34m0.10.875.913[0m [33mD arg_value_prefix: ''
[0m[34m0.10.875.913[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.10.875.913[0m [33mD name_field: 'name'
[0m[34m0.10.875.913[0m [33mD args_field: 'arguments'
[0m[34m0.10.875.913[0m [33mD id_field: ''
[0m[34m0.10.875.913[0m [33mD gen_id_field: ''
[0m[34m0.10.875.913[0m [33mD parameter_order: ''
[0m[34m0.10.875.914[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.10.876.450[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.10.876.513[0m [33mD res  add_waiting_: add task 0 to waiting list. current waiting = 0 (before add)
[0m[34m0.10.876.515[0m [33mD que          post: new task, id = 0, front = 0
[0m[34m0.10.876.561[0m [33mD que    start_loop: processing new tasks
[0m[34m0.10.876.565[0m [33mD que    start_loop: processing task, id = 0
[0m[34m0.10.876.683[0m [32mI [0mslot get_availabl: id  0 | task -1 | selected slot by LRU, t_last = -1
[34m0.10.876.685[0m [32mI [0msrv  get_availabl: updating prompt cache
[34m0.10.876.688[0m [32mI [0msrv          load:  - looking for better prompt, base f_keep = -1.000, sim = 0.000
[34m0.10.876.691[0m [32mI [0msrv        update:  - cache state: 0 prompts, 0.000 MiB (limits: 8192.000 MiB, 205312 tokens, 8589934592 est)
[34m0.10.876.693[0m [32mI [0msrv  get_availabl: prompt cache update took 0.01 ms
[34m0.10.876.708[0m [33mD slot launch_slot_: id  0 | task -1 | launching slot : {"id":0,"n_ctx":205312,"speculative":true,"is_processing":false}
[0m[34m0.10.876.724[0m [33mD common_sampler_init: prefill token: 248045 = <|im_start|>
[0m[34m0.10.876.724[0m [33mD common_sampler_init: prefill token: 74455 = assistant
[0m[34m0.10.876.725[0m [33mD common_sampler_init: prefill token: 198 = 

[0m[34m0.10.876.725[0m [33mD common_sampler_init: prefill token: 248068 = <think>
[0m[34m0.10.876.725[0m [33mD common_sampler_init: prefill token: 198 = 

[0m[34m0.10.876.742[0m [32mI [0mslot launch_slot_: id  0 | task -1 | sampler chain: logits -> ?penalties -> ?dry -> ?top-n-sigma -> top-k -> ?typical -> top-p -> min-p -> ?xtc -> temp-ext -> dist 
[34m0.10.876.748[0m [32mI [0mslot launch_slot_: id  0 | task -1 | sampler params: 
	repeat_last_n = 64, repeat_penalty = 1.000, frequency_penalty = 0.000, presence_penalty = 0.000
	dry_multiplier = 0.000, dry_base = 1.750, dry_allowed_length = 2, dry_penalty_last_n = -1
	top_k = 40, top_p = 0.950, min_p = 0.050, xtc_probability = 0.000, xtc_threshold = 0.100, typical_p = 1.000, top_n_sigma = -1.000, temp = 0.800
	mirostat = 0, mirostat_lr = 0.100, mirostat_ent = 5.000, adaptive_target = -1.000, adaptive_decay = 0.900
[34m0.10.876.749[0m [32mI [0mslot launch_slot_: id  0 | task 0 | processing task, is_child = 0
[34m0.10.876.750[0m [33mD que    start_loop: update slots
[0m[34m0.10.876.750[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.10.876.751[0m [33mD que          post: new task, id = 1, front = 0
[0m[34m0.10.876.756[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.001 ms
[34m0.10.876.758[0m [32mI [0mslot update_slots: id  0 | task 0 | new prompt, n_ctx_slot = 205312, n_keep = 0, task.n_tokens = 18
[34m0.10.876.761[0m [32mI [0mslot update_slots: id  0 | task 0 | cached n_tokens = 0, memory_seq_rm [0, end)
[34m0.10.877.179[0m [33mD slot update_slots: id  0 | task 0 | main/do_checkpoint = no, pos_min = -1, pos_max = -1
[0m[34m0.10.877.181[0m [33mD srv  update_slots: decoding batch, n_tokens = 14
[0m[34m0.10.877.183[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.10.877.184[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.10.877.186[0m [33mD set_embeddings: value = 0
[0m[34m0.10.877.228[0m [33mD output_reserve: reallocating output buffer from size 0.95 MiB to 40.95 MiB
[0m[34m0.10.887.343[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REBUILD (ubatch.n_tokens=14, n_outputs=0)
[34m0.10.887.862[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph build time: 0.464 ms
[34m0.10.888.454[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph alloc time: 0.591 ms
[34m0.10.888.464[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.009 ms, reused=1
[34m0.17.496.420[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 6607.058 ms
[34m0.17.794.003[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 6916.813 ms (n_tokens=14)
[34m0.17.796.011[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 1.154 ms (260.000 KiB)
[0m[34m0.17.797.312[0m [32mI [0msched_reserve: reserving ...
[34m0.17.797.454[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.17.834.244[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.17.834.247[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.17.834.248[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.17.835.480[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.17.835.620[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.17.835.719[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   990.95 MiB
[34m0.17.835.720[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   532.02 MiB
[34m0.17.835.720[0m [32mI [0msched_reserve: graph nodes  = 53
[34m0.17.835.721[0m [32mI [0msched_reserve: graph splits = 2
[34m0.17.835.721[0m [32mI [0msched_reserve: reserve took 38.32 ms, sched copies = 1
[34m0.17.837.026[0m [33mD output_reserve: reallocating output buffer from size 0.95 MiB to 3.81 MiB
[0m[34m0.17.838.190[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=14, n_outputs=0)
[34m0.17.838.309[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.116 ms
[34m0.17.838.328[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.018 ms
[34m0.17.838.468[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.140 ms, reused=0
[34m0.17.855.240[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 16.766 ms
[34m0.17.855.318[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 59.240 ms (n_tokens=14)
[0m[34m0.20.947.876[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 3153.661 ms
[34m0.20.948.261[0m [33mD srv  update_slots: run slots completed
[0m[34m0.20.948.405[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.20.948.405[0m [33mD que    start_loop: processing new tasks
[0m[34m0.20.948.601[0m [33mD que    start_loop: processing task, id = 1
[0m[34m0.20.948.719[0m [33mD que    start_loop: update slots
[0m[34m0.20.948.722[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.20.948.904[0m [33mD que          post: new task, id = 2, front = 0
[0m[34m0.20.949.203[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.066 ms
[34m0.20.949.315[0m [32mI [0mslot print_timing: id  0 | task 0 | prompt processing, n_tokens =     14, progress = 0.78, t =  10.07 s / 1.39 tokens per second
[34m0.20.949.316[0m [32mI [0mslot update_slots: id  0 | task 0 | cached n_tokens = 14, memory_seq_rm [14, end)
[34m0.20.955.240[0m [32mI [0mslot init_sampler: id  0 | task 0 | init sampler, took 0.33 ms, tokens: text = 18, total = 18
[34m0.20.955.291[0m [33mD slot update_slots: id  0 | task 0 | main/do_checkpoint = no, pos_min = 13, pos_max = 13
[0m[34m0.20.955.291[0m [33mD srv  update_slots: decoding batch, n_tokens = 4
[0m[34m0.20.955.457[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.20.955.458[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.20.955.507[0m [33mD set_embeddings: value = 0
[0m[34m0.20.960.599[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REBUILD (ubatch.n_tokens=4, n_outputs=1)
[34m0.20.975.258[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph build time: 13.207 ms
[34m0.20.981.374[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph alloc time: 6.113 ms
[34m0.20.981.781[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.405 ms, reused=1
[34m0.21.048.272[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 66.485 ms
[34m0.22.113.700[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1158.188 ms (n_tokens=4)
[34m0.22.114.307[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.142 ms (60.000 KiB)
[0m[34m0.22.115.515[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=4, n_outputs=0)
[34m0.22.117.453[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.859 ms
[34m0.22.118.011[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.558 ms
[34m0.22.118.158[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.147 ms, reused=0
[34m0.22.267.153[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 148.988 ms
[34m0.22.267.162[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 152.800 ms (n_tokens=4)
[0m[34m0.25.272.210[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 3158.498 ms
[34m0.25.276.277[0m [33mD [MTP-DIAG] set_logits[idx=3]: 1.087 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.25.276.446[0m [33mD [MTP-DIAG] common_sampler_sample[idx=3]: synchronize=0.001 ms, set_logits=4.037 ms
[0m[34m0.25.277.288[0m [33mD res          send: sending result for task id = 0
[0m[34m0.25.277.368[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.25.278.234[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 1, n_remaining = 15, next token:  8160 'Here'
[0m[34m0.25.278.236[0m [33mD srv  update_slots: run slots completed
[0m[34m0.25.278.237[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.25.278.237[0m [33mD que    start_loop: processing new tasks
[0m[34m0.25.278.243[0m [33mD que    start_loop: processing task, id = 2
[0m[34m0.25.278.245[0m [33mD que    start_loop: update slots
[0m[34m0.25.278.245[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.25.278.247[0m [33mD que          post: new task, id = 3, front = 0
[0m[34m0.25.278.250[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 14
[0m[34m0.25.278.597[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m0.25.278.704[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.043 ms
[34m0.25.278.730[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.025 ms
[34m0.25.278.742[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.010 ms, reused=0
[34m0.25.287.358[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 8.613 ms
[34m0.25.308.343[0m [33mD [MTP-DIAG] set_logits[idx=0]: 2.719 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.25.308.347[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.410 ms, set_logits=2.733 ms
[0m[34m0.25.308.576[0m [33mD  - seq_id 0, draft candidate   0, pos   0:    579 (   1.000) ''s'
[0m[34m0.25.308.684[0m [33mD  - seq_id 0, draft candidate   1, pos   0:    725 (   0.000) '’s'
[0m[34m0.25.308.773[0m [33mD  - seq_id 0, draft candidate   2, pos   0:   7047 (   0.000) ' thinking'
[0m[34m0.25.308.802[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 1)
[34m0.25.308.808[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m0.25.309.490[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.680 ms
[34m0.25.312.113[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.139 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.25.312.115[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.142 ms
[0m[34m0.25.312.294[0m [33mD  - seq_id 0, draft candidate   0, pos   1:    264 (   1.000) ' a'
[0m[34m0.25.312.295[0m [33mD  - seq_id 0, draft candidate   1, pos   1:   7047 (   0.000) ' thinking'
[0m[34m0.25.312.349[0m [33mD  - seq_id 0, draft candidate   2, pos   1:    821 (   0.000) ' my'
[0m[34m0.25.312.364[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 2)
[34m0.25.312.375[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.003 ms, reused=1
[34m0.25.312.619[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.243 ms
[34m0.25.315.354[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.120 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.25.315.355[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.121 ms
[0m[34m0.25.315.446[0m [33mD  - seq_id 0, draft candidate   0, pos   2:   7047 (   1.000) ' thinking'
[0m[34m0.25.315.556[0m [33mD  - seq_id 0, draft candidate   1, pos   2:  50534 (   0.000) ' Thinking'
[0m[34m0.25.315.682[0m [33mD  - seq_id 0, draft candidate   2, pos   2:  90700 (   0.000) 'Thinking'
[0m[34m0.25.315.693[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 3)
[34m0.25.315.696[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.002 ms, reused=1
[34m0.25.316.063[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.367 ms
[34m0.25.318.670[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.118 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.25.318.671[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.121 ms
[0m[34m0.25.318.846[0m [33mD  - seq_id 0, draft candidate   0, pos   3:   1817 (   0.990) ' process'
[0m[34m0.25.318.847[0m [33mD  - seq_id 0, draft candidate   1, pos   3:   7047 (   0.010) ' thinking'
[0m[34m0.25.318.899[0m [33mD  - seq_id 0, draft candidate   2, pos   3:   8340 (   0.000) ' Process'
[0m[34m0.25.318.952[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 18, call_count = 1, gen = 4
[0m[34m0.25.318.954[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 40.698 ms
[34m0.25.319.079[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=8160, #tokens=18, #draft=4, pos_next=18
[0m[34m0.25.319.083[0m [33mD srv  update_slots: decoding batch, n_tokens = 5
[0m[34m0.25.319.084[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.25.319.084[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.25.319.085[0m [33mD set_embeddings: value = 0
[0m[34m0.25.319.100[0m [33mD output_reserve: reallocating output buffer from size 40.95 MiB to 44.74 MiB
[0m[34m0.25.330.802[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REBUILD (ubatch.n_tokens=5, n_outputs=5)
[34m0.25.331.264[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph build time: 0.423 ms
[34m0.25.331.857[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph alloc time: 0.591 ms
[34m0.25.331.863[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.004 ms, reused=1
[34m0.25.346.863[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 14.997 ms
[34m0.26.378.455[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1059.363 ms (n_tokens=5)
[34m0.26.378.564[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.102 ms (80.000 KiB)
[0m[34m0.26.378.601[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=5, n_outputs=0)
[34m0.26.378.664[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.028 ms
[34m0.26.378.684[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.020 ms
[34m0.26.378.757[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.072 ms, reused=1
[34m0.26.493.550[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 114.789 ms
[34m0.26.493.556[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 114.990 ms (n_tokens=5)
[0m[34m0.29.479.829[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 3101.365 ms
[34m0.29.484.275[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.285 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.29.484.278[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.006 ms, set_logits=0.294 ms
[0m[34m0.29.484.634[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.154 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.29.484.635[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.157 ms
[0m[34m0.29.484.922[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.164 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.29.484.923[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.000 ms, set_logits=0.167 ms
[0m[34m0.29.485.219[0m [33mD [MTP-DIAG] set_logits[idx=3]: 0.160 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.29.485.220[0m [33mD [MTP-DIAG] common_sampler_sample[idx=3]: synchronize=0.001 ms, set_logits=0.163 ms
[0m[34m0.29.485.528[0m [33mD [MTP-DIAG] set_logits[idx=4]: 0.163 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.29.485.530[0m [33mD [MTP-DIAG] common_sampler_sample[idx=4]: synchronize=0.001 ms, set_logits=0.165 ms
[0m[34m0.29.485.656[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 1.681 ms (n_draft=4)
[34m0.29.485.675[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=25, ids.size=5, n_draft=4
[0m[34m0.29.486.012[0m [33mD res          send: sending result for task id = 0
[0m[34m0.29.486.013[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.29.486.016[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 2, n_remaining = 14, next token:   579 ''s'
[0m[34m0.29.486.070[0m [33mD res          send: sending result for task id = 0
[0m[34m0.29.486.071[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.29.486.071[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 3, n_remaining = 13, next token:   264 ' a'
[0m[34m0.29.486.121[0m [33mD res          send: sending result for task id = 0
[0m[34m0.29.486.121[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.29.486.122[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 4, n_remaining = 12, next token:  7047 ' thinking'
[0m[34m0.29.486.169[0m [33mD res          send: sending result for task id = 0
[0m[34m0.29.486.170[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.29.486.172[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 5, n_remaining = 11, next token:  1817 ' process'
[0m[34m0.29.486.218[0m [33mD res          send: sending result for task id = 0
[0m[34m0.29.486.219[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.29.486.219[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 6, n_remaining = 10, next token:    25 ':'
[0m[34m0.29.486.220[0m [33mD slot update_slots: id  0 | task 0 | accepted 4/4 draft tokens, new n_tokens = 23
[0m[34m0.29.486.221[0m [33mD srv  update_slots: run slots completed
[0m[34m0.29.486.222[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.29.486.222[0m [33mD que    start_loop: processing new tasks
[0m[34m0.29.486.226[0m [33mD que    start_loop: processing task, id = 3
[0m[34m0.29.486.227[0m [33mD que    start_loop: update slots
[0m[34m0.29.486.227[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.29.486.229[0m [33mD que          post: new task, id = 4, front = 0
[0m[34m0.29.486.233[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 9
[0m[34m0.29.486.284[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m0.29.486.392[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.040 ms
[34m0.29.486.421[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.026 ms
[34m0.29.486.429[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.007 ms, reused=1
[34m0.29.488.332[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1.901 ms
[34m0.29.501.539[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.161 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.29.501.542[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.007 ms, set_logits=0.168 ms
[0m[34m0.29.501.642[0m [33mD  - seq_id 0, draft candidate   0, pos   0:    271 (   1.000) '

'
[0m[34m0.29.501.719[0m [33mD  - seq_id 0, draft candidate   1, pos   0:    198 (   0.000) '
'
[0m[34m0.29.501.720[0m [33mD  - seq_id 0, draft candidate   2, pos   0:    561 (   0.000) ' The'
[0m[34m0.29.501.747[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 4)
[34m0.29.501.752[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m0.29.501.996[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.243 ms
[34m0.29.504.604[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.127 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.29.504.605[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.130 ms
[0m[34m0.29.504.697[0m [33mD  - seq_id 0, draft candidate   0, pos   1:     16 (   1.000) '1'
[0m[34m0.29.504.698[0m [33mD  - seq_id 0, draft candidate   1, pos   1:    332 (   0.000) '**'
[0m[34m0.29.504.701[0m [33mD  - seq_id 0, draft candidate   2, pos   1:    760 (   0.000) 'The'
[0m[34m0.29.504.715[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 5)
[34m0.29.504.717[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.002 ms, reused=1
[34m0.29.504.937[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.218 ms
[34m0.29.507.533[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.118 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.29.507.535[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.121 ms
[0m[34m0.29.507.626[0m [33mD  - seq_id 0, draft candidate   0, pos   2:     13 (   1.000) '.'
[0m[34m0.29.507.627[0m [33mD  - seq_id 0, draft candidate   1, pos   2:    782 (   0.000) '.S'
[0m[34m0.29.507.813[0m [33mD  - seq_id 0, draft candidate   2, pos   2: 159029 (   0.000) '.**'
[0m[34m0.29.507.823[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 6)
[34m0.29.507.825[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.001 ms, reused=1
[34m0.29.508.040[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.214 ms
[34m0.29.511.118[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.116 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.29.511.120[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.118 ms
[0m[34m0.29.511.209[0m [33mD  - seq_id 0, draft candidate   0, pos   3:    220 (   1.000) ' '
[0m[34m0.29.511.344[0m [33mD  - seq_id 0, draft candidate   1, pos   3:   2972 (   0.000) ' **'
[0m[34m0.29.511.432[0m [33mD  - seq_id 0, draft candidate   2, pos   3:  18053 (   0.000) ' Define'
[0m[34m0.29.511.434[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 23, call_count = 2, gen = 4
[0m[34m0.29.511.436[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 25.198 ms
[34m0.29.511.557[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=25, #tokens=23, #draft=4, pos_next=23
[0m[34m0.29.511.559[0m [33mD srv  update_slots: decoding batch, n_tokens = 5
[0m[34m0.29.511.560[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.29.511.560[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.29.511.561[0m [33mD set_embeddings: value = 0
[0m[34m0.29.511.585[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 2)
[34m0.29.511.589[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m0.29.522.007[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 10.416 ms
[34m0.30.553.189[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1041.617 ms (n_tokens=5)
[34m0.30.553.210[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.015 ms (80.000 KiB)
[0m[34m0.30.556.174[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=5, n_outputs=0)
[34m0.30.556.297[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.023 ms
[34m0.30.556.321[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.023 ms
[34m0.30.556.332[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.010 ms, reused=1
[34m0.30.671.602[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 115.265 ms
[34m0.30.671.610[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 118.397 ms (n_tokens=5)
[0m[34m0.33.652.667[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 3099.467 ms
[34m0.33.653.380[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.268 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.33.653.382[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.005 ms, set_logits=0.276 ms
[0m[34m0.33.653.767[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.200 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.33.653.768[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.204 ms
[0m[34m0.33.654.093[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.175 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.33.654.094[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.001 ms, set_logits=0.177 ms
[0m[34m0.33.654.393[0m [33mD [MTP-DIAG] set_logits[idx=3]: 0.160 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.33.654.394[0m [33mD [MTP-DIAG] common_sampler_sample[idx=3]: synchronize=0.001 ms, set_logits=0.163 ms
[0m[34m0.33.654.668[0m [33mD [MTP-DIAG] set_logits[idx=4]: 0.152 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.33.654.679[0m [33mD [MTP-DIAG] common_sampler_sample[idx=4]: synchronize=0.001 ms, set_logits=0.155 ms
[0m[34m0.33.654.791[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 1.691 ms (n_draft=4)
[34m0.33.654.802[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=2972, ids.size=5, n_draft=4
[0m[34m0.33.657.975[0m [33mD res          send: sending result for task id = 0
[0m[34m0.33.657.978[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.33.657.980[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 7, n_remaining = 9, next token:   271 '

'
[0m[34m0.33.658.033[0m [33mD res          send: sending result for task id = 0
[0m[34m0.33.658.034[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.33.658.034[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 8, n_remaining = 8, next token:    16 '1'
[0m[34m0.33.658.036[0m [33mD res          send: sending result for task id = 0
[0m[34m0.33.658.036[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.33.658.036[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 9, n_remaining = 7, next token:    13 '.'
[0m[34m0.33.658.083[0m [33mD res          send: sending result for task id = 0
[0m[34m0.33.658.083[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.33.658.084[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 10, n_remaining = 6, next token:   220 ' '
[0m[34m0.33.658.125[0m [33mD res          send: sending result for task id = 0
[0m[34m0.33.658.189[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.33.658.190[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 11, n_remaining = 5, next token:  2972 ' **'
[0m[34m0.33.658.190[0m [33mD slot update_slots: id  0 | task 0 | accepted 4/4 draft tokens, new n_tokens = 28
[0m[34m0.33.658.191[0m [33mD srv  update_slots: run slots completed
[0m[34m0.33.658.192[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.33.658.193[0m [33mD que    start_loop: processing new tasks
[0m[34m0.33.658.197[0m [33mD que    start_loop: processing task, id = 4
[0m[34m0.33.658.198[0m [33mD que    start_loop: update slots
[0m[34m0.33.658.198[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.33.658.199[0m [33mD que          post: new task, id = 5, front = 0
[0m[34m0.33.658.202[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 4
[0m[34m0.33.658.242[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m0.33.658.338[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.043 ms
[34m0.33.658.364[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.025 ms
[34m0.33.658.372[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.007 ms, reused=1
[34m0.33.660.138[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1.762 ms
[34m0.33.673.352[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.164 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.33.673.355[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.006 ms, set_logits=0.171 ms
[0m[34m0.33.673.633[0m [33mD  - seq_id 0, draft candidate   0, pos   0:   2014 (   0.999) 'An'
[0m[34m0.33.673.715[0m [33mD  - seq_id 0, draft candidate   1, pos   0:   1421 (   0.001) 'User'
[0m[34m0.33.673.810[0m [33mD  - seq_id 0, draft candidate   2, pos   0:  90010 (   0.000) 'analyze'
[0m[34m0.33.673.838[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 7)
[34m0.33.673.844[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m0.33.674.239[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.394 ms
[34m0.33.676.852[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.127 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.33.676.854[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.130 ms
[0m[34m0.33.677.044[0m [33mD  - seq_id 0, draft candidate   0, pos   1:  53983 (   1.000) 'alyze'
[0m[34m0.33.677.129[0m [33mD  - seq_id 0, draft candidate   1, pos   1:   5595 (   0.000) 'aly'
[0m[34m0.33.677.212[0m [33mD  - seq_id 0, draft candidate   2, pos   1:   1294 (   0.000) 'aph'
[0m[34m0.33.677.227[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 8)
[34m0.33.677.230[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.002 ms, reused=1
[34m0.33.677.594[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.362 ms
[34m0.33.680.197[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.117 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.33.680.199[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.120 ms
[0m[34m0.33.680.393[0m [33mD  - seq_id 0, draft candidate   0, pos   2:   2570 (   0.999) ' User'
[0m[34m0.33.680.476[0m [33mD  - seq_id 0, draft candidate   1, pos   2:   1156 (   0.001) ' user'
[0m[34m0.33.680.477[0m [33mD  - seq_id 0, draft candidate   2, pos   2:    279 (   0.000) ' the'
[0m[34m0.33.680.487[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 9)
[34m0.33.680.489[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.003 ms, reused=1
[34m0.33.680.816[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.325 ms
[34m0.33.683.456[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.137 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.33.683.457[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.140 ms
[0m[34m0.33.683.631[0m [33mD  - seq_id 0, draft candidate   0, pos   3:   5396 (   0.977) ' Input'
[0m[34m0.33.683.712[0m [33mD  - seq_id 0, draft candidate   1, pos   3:   5952 (   0.014) ' Request'
[0m[34m0.33.683.795[0m [33mD  - seq_id 0, draft candidate   2, pos   3:  11033 (   0.005) ' Query'
[0m[34m0.33.683.797[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 28, call_count = 3, gen = 4
[0m[34m0.33.683.799[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 25.592 ms
[34m0.33.683.921[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=2972, #tokens=28, #draft=4, pos_next=28
[0m[34m0.33.683.973[0m [33mD srv  update_slots: decoding batch, n_tokens = 5
[0m[34m0.33.683.974[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.33.683.974[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.33.683.975[0m [33mD set_embeddings: value = 0
[0m[34m0.33.683.993[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 3)
[34m0.33.683.997[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.004 ms, reused=1
[34m0.33.694.675[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 10.676 ms
[34m0.34.723.763[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1039.782 ms (n_tokens=5)
[34m0.34.723.782[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.013 ms (80.000 KiB)
[0m[34m0.34.723.816[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=5, n_outputs=0)
[34m0.34.726.748[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.028 ms
[34m0.34.726.850[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.037 ms
[34m0.34.726.922[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.012 ms, reused=1
[34m0.34.840.102[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 113.176 ms
[34m0.34.840.108[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 116.323 ms (n_tokens=5)
[0m[34m0.37.828.905[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 3105.132 ms
[34m0.37.829.612[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.264 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.37.829.614[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.273 ms
[0m[34m0.37.830.001[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.195 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.37.830.003[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.199 ms
[0m[34m0.37.830.317[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.166 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.37.830.318[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.001 ms, set_logits=0.169 ms
[0m[34m0.37.830.627[0m [33mD [MTP-DIAG] set_logits[idx=3]: 0.157 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.37.830.629[0m [33mD [MTP-DIAG] common_sampler_sample[idx=3]: synchronize=0.001 ms, set_logits=0.159 ms
[0m[34m0.37.830.862[0m [33mD [MTP-DIAG] set_logits[idx=4]: 0.135 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.37.830.863[0m [33mD [MTP-DIAG] common_sampler_sample[idx=4]: synchronize=0.001 ms, set_logits=0.138 ms
[0m[34m0.37.830.959[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 1.622 ms (n_draft=4)
[34m0.37.830.973[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=64700, ids.size=5, n_draft=4
[0m[34m0.37.831.338[0m [33mD res          send: sending result for task id = 0
[0m[34m0.37.831.339[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.37.831.342[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 12, n_remaining = 4, next token:  2014 'An'
[0m[34m0.37.831.489[0m [33mD res          send: sending result for task id = 0
[0m[34m0.37.831.491[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.37.831.493[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 13, n_remaining = 3, next token: 53983 'alyze'
[0m[34m0.37.831.497[0m [33mD res          send: sending result for task id = 0
[0m[34m0.37.831.497[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.37.831.498[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 14, n_remaining = 2, next token:  2570 ' User'
[0m[34m0.37.831.499[0m [33mD res          send: sending result for task id = 0
[0m[34m0.37.831.499[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.37.831.500[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 15, n_remaining = 1, next token:  5396 ' Input'
[0m[34m0.37.831.722[0m [33mD res          send: sending result for task id = 0
[0m[34m0.37.831.724[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.37.831.725[0m [33mD slot process_toke: id  0 | task 0 | stopped by limit, n_decoded = 16, n_predict = 16
[0m[34m0.37.831.727[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 16, n_remaining = 0, next token: 64700 ':**'
[0m[34m0.37.831.731[0m [32mI [0mslot print_timing: id  0 | task 0 | prompt eval time =   14400.07 ms /    18 tokens (  800.00 ms per token,     1.25 tokens per second)
[34m0.37.831.732[0m [32mI [0mslot print_timing: id  0 | task 0 |        eval time =   12554.14 ms /    16 tokens (  784.63 ms per token,     1.27 tokens per second)
[34m0.37.831.787[0m [32mI [0mslot print_timing: id  0 | task 0 |       total time =   26954.21 ms /    34 tokens
[34m0.37.831.790[0m [32mI [0mslot print_timing: id  0 | task 0 |    graphs reused =          3
[34m0.37.831.790[0m [32mI [0mslot print_timing: id  0 | task 0 | draft acceptance = 1.00000 (   12 accepted /    12 generated)
[34m0.37.832.325[0m [32mI [0mstatistics        draft-mtp: #calls(b,g,a) =    1      3      3, #gen drafts =      3, #acc drafts =     3, #gen tokens =     12, #acc tokens =    12, dur(b,g,a) = 0.015, 91.434, 0.010 ms
[34m0.37.833.113[0m [33mD res          send: sending result for task id = 0
[0m[34m0.37.833.114[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.37.833.116[0m [32mI [0mslot      release: id  0 | task 0 | stop processing: n_tokens = 33, truncated = 0
[34m0.37.833.174[0m [33mD slot        reset: id  0 | task 0 | 
[0m[34m0.37.833.179[0m [33mD slot update_slots: id  0 | task -1 | accepted 4/4 draft tokens, new n_tokens = 33
[0m[34m0.37.833.181[0m [33mD srv  update_slots: run slots completed
[0m[34m0.37.833.182[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.37.833.182[0m [33mD que    start_loop: processing new tasks
[0m[34m0.37.833.184[0m [33mD que    start_loop: processing task, id = 5
[0m[34m0.37.833.185[0m [33mD que    start_loop: update slots
[0m[34m0.37.833.186[0m [32mI [0msrv  update_slots: all slots are idle
[34m0.37.833.186[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.37.833.322[0m [33mD Parsed message: {"role":"assistant","content":"","reasoning_content":"Here's a thinking process:\n\n1.  **Analyze User Input:**"}
[0m[34m0.37.833.437[0m [33mD res  remove_waiti: remove task 0 from waiting list. current waiting = 1 (before remove)
[0m[34m0.37.833.439[0m [33mD srv          stop: all tasks already finished, no need to cancel
[0m[34m0.48.082.506[0m [33mD que    start_loop: processing new tasks
[0m[34m0.48.082.671[0m [33mD que    start_loop: terminate
[0m