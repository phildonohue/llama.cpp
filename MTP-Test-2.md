[34m0.00.282.144[0m [32mI [0msrv    load_model: loading model '/home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf'
[34m0.00.282.181[0m [32mI [0mcommon_init_result: fitting params to device memory ...
[34m0.00.282.181[0m [32mI [0mcommon_init_result: (for bugs during this step try to reproduce them with -fit off, or provide --verbose logs if the bug only occurs with -fit on)
[34m0.00.282.188[0m [32mI [0mcommon_params_fit_impl: getting device memory data for initial parameters:
[34m0.00.324.473[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.324.496[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.324.502[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.324.503[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.324.504[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.324.507[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.324.507[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.324.508[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.324.508[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.324.508[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.324.508[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.324.509[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.324.509[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.324.510[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.324.510[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.324.511[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.324.511[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.324.512[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.324.521[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.324.521[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.324.521[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.324.521[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.324.522[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.324.522[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.324.522[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.324.523[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.324.524[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.324.525[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.324.525[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.324.526[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.324.526[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.324.526[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.324.526[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.324.526[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.324.527[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.324.527[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.324.527[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.324.527[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.324.527[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.324.528[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.341.773[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.346.205[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.362.702[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.362.703[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.362.704[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.362.704[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.362.704[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.362.706[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.362.706[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.362.706[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.362.707[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.362.707[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.362.707[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.362.708[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.362.710[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.362.710[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.362.710[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.362.710[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.362.710[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.362.712[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.362.713[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.362.715[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.362.983[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32572 MiB free
[34m0.00.432.935[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.00.446.480[0m [32mI [0mload: 0 unused tokens
[34m0.00.446.491[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.00.446.491[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.00.446.492[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.00.446.492[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.00.446.492[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.00.446.493[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.00.446.493[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.00.446.493[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.00.446.493[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.00.446.494[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.00.446.723[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.00.447.862[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.00.447.928[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.00.448.095[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.00.450.151[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.00.450.462[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.00.453.514[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.00.457.691[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.00.458.820[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.00.459.706[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.00.460.357[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.00.461.221[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.00.469.231[0m [32mI [0mload: printing all EOG tokens:
[34m0.00.469.233[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.00.469.233[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.00.469.233[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.00.469.233[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.00.469.233[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.00.469.560[0m [32mI [0mload: special tokens cache size = 33
[34m0.00.518.198[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.00.518.207[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.00.518.208[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.00.518.208[0m [32mI [0mprint_info: no_alloc              = 1
[34m0.00.518.208[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.00.518.208[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.00.518.209[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.00.518.209[0m [32mI [0mprint_info: n_layer               = 65
[34m0.00.518.214[0m [32mI [0mprint_info: n_head                = 24
[34m0.00.518.215[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.00.518.215[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.00.518.215[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.00.518.216[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.00.518.216[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.00.518.216[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.00.518.218[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.00.518.219[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.00.518.220[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.00.518.220[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.00.518.222[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.00.518.222[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.00.518.222[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.00.518.222[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.00.518.222[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.00.518.222[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.00.518.223[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.00.518.224[0m [32mI [0mprint_info: n_expert              = 0
[34m0.00.518.224[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.00.518.224[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.00.518.224[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.00.518.224[0m [32mI [0mprint_info: causal attn           = 1
[34m0.00.518.224[0m [32mI [0mprint_info: pooling type          = -1
[34m0.00.518.224[0m [32mI [0mprint_info: rope type             = 40
[34m0.00.518.224[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.00.518.225[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.00.518.226[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.00.518.226[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.00.518.226[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.00.518.226[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.00.518.226[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.00.518.227[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.00.518.227[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.00.518.227[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.00.518.227[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.00.518.227[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.00.518.227[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.00.518.227[0m [32mI [0mprint_info: model type            = 27B
[34m0.00.518.228[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.00.518.228[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.00.518.229[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.00.518.229[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.00.518.229[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.00.518.230[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.00.518.230[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.00.518.230[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.00.518.230[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.00.518.230[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.00.518.230[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.00.518.230[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.00.518.230[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.00.518.231[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.00.518.231[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.00.518.231[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.00.518.231[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.00.518.231[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.00.518.231[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.00.518.231[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.00.518.231[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.00.518.232[0m [32mI [0mprint_info: max token length      = 256
[34m0.00.518.232[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = false, direct_io = false)
[34m0.00.518.436[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.437[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.437[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.437[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.437[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.437[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.437[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.437[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.438[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.438[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.438[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.438[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.439[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.439[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.439[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.439[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.439[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.439[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.439[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.439[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.440[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.440[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.440[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.440[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.440[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.440[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.440[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.440[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.441[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.441[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.441[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.442[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.442[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.442[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.442[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.442[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.442[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.442[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.443[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.443[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.443[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.443[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.443[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.443[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.443[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.443[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.444[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.444[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.444[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.444[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.444[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.444[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.444[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.444[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.445[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.445[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.445[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.445[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.445[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.445[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.445[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.445[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.445[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.446[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.446[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.446[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.518.504[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.00.518.513[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.00.518.517[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.00.518.521[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.00.518.525[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.00.518.532[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.00.518.535[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.00.518.540[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.00.518.543[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.00.518.546[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.00.518.549[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.00.518.551[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.00.518.554[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.00.518.557[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.00.518.559[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.00.518.563[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.00.518.565[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.00.518.568[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.00.518.571[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.00.518.574[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.00.518.578[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.00.518.590[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.00.518.592[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.00.518.595[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.00.518.598[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.00.518.600[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.00.518.604[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.00.518.607[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.00.518.609[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.00.518.612[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.00.518.614[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.00.518.617[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.00.518.620[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.00.518.623[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.00.518.627[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.00.518.631[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.00.518.633[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.00.518.636[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.00.518.639[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.00.518.641[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.00.518.644[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.00.518.646[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.00.518.649[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.00.518.651[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.00.518.654[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.00.518.656[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.00.518.659[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.00.518.663[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.00.518.667[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.00.518.669[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.00.518.674[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.00.518.677[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.00.518.680[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.00.518.682[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.00.518.685[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.00.518.687[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.00.518.690[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.00.518.692[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.00.518.695[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.00.518.698[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.00.518.701[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.00.518.703[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.00.518.706[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.00.518.708[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.00.518.711[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.00.518.713[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.00.518.715[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.00.518.718[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.00.518.720[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.00.518.723[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.00.518.735[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.00.518.738[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.00.518.741[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.00.518.743[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.00.518.746[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.00.518.749[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.00.518.751[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.00.518.754[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.00.518.756[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.00.518.759[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.00.518.761[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.00.518.764[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.00.518.767[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.00.518.770[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.00.518.772[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.00.518.775[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.00.518.777[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.00.518.780[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.00.518.782[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.00.518.785[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.00.518.787[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.00.518.791[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.00.518.795[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.00.518.799[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.00.518.801[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.00.518.803[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.00.518.806[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.00.518.808[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.00.518.810[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.00.518.813[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.00.518.816[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.00.518.819[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.00.518.821[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.00.518.827[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.00.518.832[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.00.518.834[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.00.518.837[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.00.518.839[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.00.518.841[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.00.518.844[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.00.518.846[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.00.518.849[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.00.518.856[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.00.518.859[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.00.518.873[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.00.518.877[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.00.518.879[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.00.518.882[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.00.518.884[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.00.518.887[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.00.518.889[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.00.518.892[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.00.518.894[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.00.518.897[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.00.518.900[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.00.518.902[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.00.518.906[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.00.518.908[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.00.518.911[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.00.518.913[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.00.518.940[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.00.518.942[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.00.518.945[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.00.518.947[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.00.518.950[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.00.518.952[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.00.518.954[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.00.518.958[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.00.518.961[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.00.518.964[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.00.518.967[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.00.518.970[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.00.518.973[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.00.518.975[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.00.518.978[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.00.518.980[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.00.518.983[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.00.518.985[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.00.518.989[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.00.518.992[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.00.518.995[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.00.518.997[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.00.519.000[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.00.519.004[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.00.519.007[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.00.519.009[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.00.519.015[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.00.519.018[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.00.519.021[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.00.519.024[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.00.519.027[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.00.519.030[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.00.519.032[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.00.519.035[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.00.519.038[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.00.519.041[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.00.519.045[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.00.519.047[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.00.519.050[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.00.519.052[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.00.519.055[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.00.519.058[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.00.519.061[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.00.519.063[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.00.519.066[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.00.519.068[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.00.519.071[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.00.519.073[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.00.519.076[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.00.519.078[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.00.519.081[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.00.519.083[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.00.519.087[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.00.519.089[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.00.519.092[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.00.519.094[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.00.519.097[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.00.519.099[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.00.519.101[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.00.519.104[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.00.519.107[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.00.519.109[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.00.519.112[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.00.519.116[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.00.519.118[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.00.519.121[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.00.519.124[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.00.519.126[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.00.519.129[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.00.519.131[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.00.519.134[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.00.519.137[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.00.519.140[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.00.519.142[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.00.519.146[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.00.519.149[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.00.519.152[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.00.519.155[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.00.519.158[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.00.519.163[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.00.519.166[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.00.519.169[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.00.519.171[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.00.519.174[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.00.519.177[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.00.519.181[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.00.519.184[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.00.519.187[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.00.519.189[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.00.519.192[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.00.519.195[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.00.519.197[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.00.519.200[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.00.519.202[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.00.519.205[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.00.519.207[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.00.519.211[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.00.519.214[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.00.519.216[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.00.519.219[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.00.519.222[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.00.519.224[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.00.519.227[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.00.519.230[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.00.519.232[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.00.519.235[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.00.519.237[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.00.519.241[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.00.519.244[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.00.519.246[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.00.519.249[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.00.519.251[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.00.519.254[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.00.519.256[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.00.519.259[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.00.519.262[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.00.519.264[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.00.519.267[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.00.519.270[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.00.519.273[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.00.519.276[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.00.519.278[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.00.519.281[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.00.519.284[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.00.519.286[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.00.519.289[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.00.519.291[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.00.519.294[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.00.519.297[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.00.519.300[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.00.519.304[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.00.519.306[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.00.519.312[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.00.519.315[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.00.519.317[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.00.519.320[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.00.519.322[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.00.519.325[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.00.519.327[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.00.519.330[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.00.519.333[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.00.519.336[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.00.519.339[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.00.519.341[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.00.519.344[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.00.519.346[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.00.519.349[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.00.519.352[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.00.519.354[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.00.519.357[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.00.519.359[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.00.519.362[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.00.519.365[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.00.519.368[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.00.519.371[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.00.519.373[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.00.519.376[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.00.519.379[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.00.519.381[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.00.519.384[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.00.519.387[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.00.519.389[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.00.519.392[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.00.519.395[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.00.519.398[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.00.519.400[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.00.519.403[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.00.519.406[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.00.519.408[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.00.519.411[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.00.519.414[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.00.519.416[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.00.519.419[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.00.519.421[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.00.519.425[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.00.519.428[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.00.519.430[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.00.519.433[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.00.519.435[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.00.519.438[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.00.519.441[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.00.519.443[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.00.519.447[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.00.519.450[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.00.519.452[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.00.519.459[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.00.519.462[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.00.519.465[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.00.519.467[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.00.519.470[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.00.519.472[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.00.519.475[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.00.519.478[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.00.519.480[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.00.519.483[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.00.519.486[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.00.519.489[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.00.519.492[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.00.519.494[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.00.519.497[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.00.519.500[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.00.519.502[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.00.519.505[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.00.519.507[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.00.519.510[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.00.519.512[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.00.519.515[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.00.519.518[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.00.519.522[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.00.519.525[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.00.519.527[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.00.519.530[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.00.519.532[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.00.519.535[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.00.519.537[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.00.519.540[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.00.519.543[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.00.519.545[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.00.519.548[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.00.519.551[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.00.519.554[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.00.519.557[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.00.519.559[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.00.519.562[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.00.519.565[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.00.519.567[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.00.519.570[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.00.519.572[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.00.519.575[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.00.519.578[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.00.519.581[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.00.519.584[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.00.519.586[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.00.519.589[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.00.519.592[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.00.519.595[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.00.519.598[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.00.519.601[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.00.519.606[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.00.519.609[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.00.519.612[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.00.519.615[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.00.519.618[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.00.519.620[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.00.519.623[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.00.519.626[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.00.519.628[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.00.519.631[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.00.519.634[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.00.519.637[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.00.519.639[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.00.519.642[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.00.519.645[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.00.519.648[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.00.519.651[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.00.519.653[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.00.519.656[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.00.519.659[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.00.519.661[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.00.519.664[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.00.519.667[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.00.519.670[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.00.519.673[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.00.519.677[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.00.519.680[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.00.519.682[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.00.519.685[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.00.519.688[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.00.519.690[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.00.519.693[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.00.519.696[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.00.519.699[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.00.519.701[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.00.519.704[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.00.519.708[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.00.519.711[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.00.519.713[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.00.519.716[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.00.519.719[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.00.519.721[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.00.519.724[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.00.519.727[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.00.519.729[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.00.519.732[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.00.519.735[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.00.519.738[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.00.519.741[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.00.519.744[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.00.519.748[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.00.519.751[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.00.519.753[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.00.519.759[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.00.519.762[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.00.519.765[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.00.519.767[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.00.519.770[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.00.519.773[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.00.519.777[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.00.519.780[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.00.519.782[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.00.519.785[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.00.519.788[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.00.519.791[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.00.519.793[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.00.519.796[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.00.519.799[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.00.519.802[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.00.519.804[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.00.519.808[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.00.519.811[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.00.519.814[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.00.519.816[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.00.519.819[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.00.519.822[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.00.519.825[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.00.519.827[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.00.519.830[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.00.519.833[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.00.519.836[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.00.519.841[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.00.519.843[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.00.519.846[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.00.519.849[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.00.519.854[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.00.519.857[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.00.519.859[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.00.519.862[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.00.519.865[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.00.519.868[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.00.519.871[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.00.519.874[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.00.519.877[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.00.519.880[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.00.519.882[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.00.519.885[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.00.519.888[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.00.519.891[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.00.519.894[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.00.519.896[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.00.519.899[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.00.519.902[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.00.519.907[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.00.519.910[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.00.519.913[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.00.519.919[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.00.519.922[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.00.519.924[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.00.519.927[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.00.519.930[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.00.519.933[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.00.519.935[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.00.519.938[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.00.519.942[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.00.519.945[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.00.519.948[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.00.519.950[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.00.519.953[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.00.519.956[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.00.519.959[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.00.519.961[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.00.519.964[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.00.519.967[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.00.519.970[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.00.519.973[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.00.519.976[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.00.519.979[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.00.519.982[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.00.519.985[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.00.519.987[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.00.519.990[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.00.519.993[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.00.519.996[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.00.519.998[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.00.520.001[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.00.520.005[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.00.520.007[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.00.520.010[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.00.520.013[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.00.520.016[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.00.520.019[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.00.520.022[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.00.520.024[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.00.520.027[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.00.520.030[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.00.520.033[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.00.520.036[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.00.520.040[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.00.520.043[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.00.520.046[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.00.520.049[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.00.520.051[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.00.520.054[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.00.520.058[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.00.520.061[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.00.520.065[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.00.520.068[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.00.520.071[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.00.520.078[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.00.520.081[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.00.520.084[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.00.520.087[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.00.520.090[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.00.520.093[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.00.520.096[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.00.520.099[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.00.520.102[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.00.520.105[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.00.520.108[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.00.520.112[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.00.520.115[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.00.520.118[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.00.520.121[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.00.520.123[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.00.520.126[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.00.520.129[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.00.520.132[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.00.520.135[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.00.520.138[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.00.520.141[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.00.520.145[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.00.520.148[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.00.520.151[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.00.520.154[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.00.520.157[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.00.520.160[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.00.520.163[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.00.520.165[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.00.520.168[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.00.520.171[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.00.520.174[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.00.520.178[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.00.520.181[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.00.520.184[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.00.520.187[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.00.520.190[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.00.520.193[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.00.520.196[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.00.520.199[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.00.520.202[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.00.520.205[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.00.520.207[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.00.520.211[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.00.520.214[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.00.520.217[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.00.520.220[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.00.520.223[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.00.520.226[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.00.520.230[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.00.520.233[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.00.520.236[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.00.520.242[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.00.520.245[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.00.520.249[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.00.520.252[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.00.520.255[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.00.520.258[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.00.520.261[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.00.520.264[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.00.520.267[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.00.520.270[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.00.520.273[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.00.520.276[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.00.520.279[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.00.520.282[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.00.520.286[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.00.520.289[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.00.520.292[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.00.520.295[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.00.520.298[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.00.520.301[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.00.520.303[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.00.520.306[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.00.520.309[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.00.520.312[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.00.520.316[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.00.520.319[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.00.520.322[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.00.520.325[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.00.520.328[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.00.520.331[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.00.520.334[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.00.520.337[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.00.520.339[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.00.520.342[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.00.520.345[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.00.520.348[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.00.520.352[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.00.520.355[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.00.520.358[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.00.520.361[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.00.520.364[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.00.520.367[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.00.520.369[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.00.520.372[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.00.520.375[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.00.520.378[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.00.520.381[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.00.520.385[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.00.520.388[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.00.520.391[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.00.520.395[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.00.520.398[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.00.520.401[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.00.520.407[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.00.520.410[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.00.520.413[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.00.520.416[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.00.520.419[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.00.520.422[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.00.520.425[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.00.520.428[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.00.520.431[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.00.520.434[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.00.520.437[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.00.520.440[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.00.520.443[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.00.520.446[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.00.520.449[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.00.520.452[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.00.520.456[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.00.520.459[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.00.520.462[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.00.520.465[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.00.520.467[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.00.520.470[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.00.520.473[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.00.520.476[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.00.520.479[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.00.520.482[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.00.520.485[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.00.520.489[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.00.520.492[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.00.520.495[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.00.520.497[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.00.520.500[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.00.520.503[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.00.520.506[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.00.520.509[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.00.520.512[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.00.520.515[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.00.520.518[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.00.520.521[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.00.520.524[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.00.520.527[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.00.520.530[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.00.520.533[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.00.520.536[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.00.520.539[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.00.520.542[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.00.520.545[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.00.520.547[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.00.520.550[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.00.520.553[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.00.520.558[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.00.520.561[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.00.520.564[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.00.520.571[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.00.520.574[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.00.520.576[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.00.520.579[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.00.520.582[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.00.520.585[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.00.520.588[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.00.520.591[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.00.520.595[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.00.520.598[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.00.520.601[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.00.520.604[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.00.520.607[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.00.520.610[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.00.520.613[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.00.520.616[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.00.520.619[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.00.520.622[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.00.520.625[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.00.520.628[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.00.520.631[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.00.520.635[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.00.520.638[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.00.520.641[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.00.520.644[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.00.520.647[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.00.520.650[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.00.520.653[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.00.520.656[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.00.520.659[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.00.520.663[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.00.520.666[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.00.520.669[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.00.520.672[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.00.520.676[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.00.520.679[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.00.520.682[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.00.520.685[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.00.520.688[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.00.520.691[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.00.520.694[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.00.520.698[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.00.520.701[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.00.520.704[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.00.520.707[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.00.520.710[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.00.520.713[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.00.520.716[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.00.520.719[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.00.520.723[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.00.520.727[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.00.520.730[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.00.520.734[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.00.520.741[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.00.520.744[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.00.520.747[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.00.520.750[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.00.520.753[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.00.520.756[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.00.520.759[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.00.520.763[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.00.520.766[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.00.520.769[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.00.520.773[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.00.520.776[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.00.520.779[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.00.520.782[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.00.520.785[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.00.520.788[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.00.520.791[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.00.520.794[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.00.520.797[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.00.520.800[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.00.520.803[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.00.520.807[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.00.520.810[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.00.520.813[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.00.520.817[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.00.520.820[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.00.520.823[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.00.520.826[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.00.520.829[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.00.520.832[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.00.520.835[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.00.520.838[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.00.520.841[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.00.520.845[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.00.520.848[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.00.520.853[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.00.520.857[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.00.520.860[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.00.520.863[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.00.520.866[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.00.520.869[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.00.520.872[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.00.520.875[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.00.520.878[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.00.520.882[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.00.520.885[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.00.520.888[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.00.520.891[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.00.520.894[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.00.520.897[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.00.520.901[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.00.520.904[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.00.520.908[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.00.520.915[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.00.520.918[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.00.520.923[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.00.520.926[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.00.520.929[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.00.520.932[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.00.520.935[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.00.520.938[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.00.520.942[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.00.520.945[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.00.520.948[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.00.520.951[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.00.520.954[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.00.520.958[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.00.520.961[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.00.520.964[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.00.520.967[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.00.520.970[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.00.520.973[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.00.520.976[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.00.520.979[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.00.520.983[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.00.520.986[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.00.520.989[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.00.520.993[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.00.520.996[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.00.521.000[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.00.521.003[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.00.521.006[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.00.521.009[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.00.521.012[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.00.521.015[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.00.521.018[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.00.521.021[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.00.521.024[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.00.521.029[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.00.521.032[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.00.521.035[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.00.521.038[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.00.521.042[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.00.521.045[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.00.521.048[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.00.521.051[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.00.521.054[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.00.521.057[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.00.521.061[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.00.521.065[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.00.521.068[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.00.521.071[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.00.521.075[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.00.521.080[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.00.521.083[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.00.521.086[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.00.521.094[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.00.521.097[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.00.521.101[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.00.521.104[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.00.521.107[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.00.521.112[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.00.521.115[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.00.521.119[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.00.521.124[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.00.521.128[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.00.521.131[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.00.521.139[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.00.521.142[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.00.521.146[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.00.521.150[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.00.521.153[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.00.521.158[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.00.521.162[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.00.521.165[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.00.521.169[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.00.521.176[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.00.522.244[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.00.522.376[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.00.522.376[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.00.522.377[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.00.522.379[0m [32mI [0mload_tensors:          CPU model buffer size =     0.00 MiB
[34m0.00.522.379[0m [32mI [0mload_tensors:        SYCL0 model buffer size =     0.00 MiB
[34m0.00.525.115[0m [32mI [0mllama_context: constructing llama_context
[34m0.00.525.116[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.00.525.116[0m [32mI [0mllama_context: n_ctx         = 262144
[34m0.00.525.116[0m [32mI [0mllama_context: n_ctx_seq     = 262144
[34m0.00.525.116[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.00.525.116[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.00.525.117[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.00.525.117[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.00.525.117[0m [32mI [0mllama_context: kv_unified    = false
[34m0.00.525.119[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.00.525.119[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.00.525.119[0m [32mI [0mllama_context: n_rs_seq      = 0
[34m0.00.525.122[0m [32mI [0mBuild with Macros:
[34m0.00.525.123[0m [32mI [0m  GGML_SYCL_FORCE_MMQ: no
[34m0.00.525.123[0m [32mI [0m  GGML_SYCL_F16: yes
[34m0.00.525.123[0m [32mI [0m  GGML_SYCL_GRAPH: yes
[34m0.00.525.123[0m [32mI [0m  GGML_SYCL_DNNL: yes
[34m0.00.525.123[0m [32mI [0m  GGML_SYCL_SUPPORT_LEVEL_ZERO: yes
[34m0.00.525.123[0m [32mI [0mRunning with Environment Variables:
[34m0.00.525.123[0m [32mI [0m  GGML_SYCL_DEBUG: 0
[34m0.00.525.123[0m [32mI [0m  GGML_SYCL_DISABLE_OPT: 0
[34m0.00.525.123[0m [32mI [0m  GGML_SYCL_DISABLE_GRAPH: 1
[34m0.00.525.123[0m [32mI [0m  GGML_SYCL_ENABLE_LEVEL_ZERO: 1
[34m0.00.525.123[0m [32mI [0m  GGML_SYCL_DISABLE_DNN: 0
[34m0.00.525.124[0m [32mI [0m  GGML_SYCL_PRIORITIZE_DMMV: 0
[34m0.00.525.124[0m [32mI [0m  GGML_SYCL_USE_ASYNC_MEM_OP: 1
[34m0.00.525.124[0m [32mI [0m  GGML_SYCL_ENABLE_FLASH_ATTN: 1
[34m0.00.525.125[0m [32mI [0mFound 1 SYCL devices:
[34m0.00.525.126[0m [32mI [0m|  |                   |                                       |       |Max    |        |Max  |Global |                     |
[34m0.00.525.126[0m [32mI [0m|  |                   |                                       |       |compute|Max work|sub  |mem    |                     |
[34m0.00.525.126[0m [32mI [0m|ID|        Device Type|                                   Name|Version|units  |group   |group|size   |       Driver version|
[34m0.00.525.126[0m [32mI [0m|--|-------------------|---------------------------------------|-------|-------|--------|-----|-------|---------------------|
[34m0.00.525.225[0m [32mI [0m| 0| [level_zero:gpu:0]|                Intel Graphics [0xe223]|   20.2|    256|    1024|   32| 34242M|         1.15.37833+4|
[34m0.00.525.226[0m [32mI [0mSYCL Optimization Feature:
[34m0.00.525.226[0m [32mI [0m|ID|        Device Type|Reorder|
[34m0.00.525.226[0m [32mI [0m|--|-------------------|-------|
[34m0.00.525.228[0m [32mI [0m| 0| [level_zero:gpu:0]|      Y|
[34m0.00.525.236[0m [33mD set_abort_callback: call
[0m[34m0.00.525.282[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.00.528.024[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.00.528.025[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.00.528.025[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.00.528.026[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.00.528.032[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.00.528.032[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.00.528.032[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.00.528.032[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.00.528.033[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.00.528.033[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.00.528.033[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.00.528.033[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.00.528.034[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.00.528.034[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.00.528.034[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.00.528.034[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.00.528.035[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.00.528.035[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.00.528.035[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.00.528.035[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.00.528.036[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.00.528.036[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.00.528.036[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.00.528.036[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.00.528.036[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.00.528.037[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.00.528.037[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.00.528.037[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.00.528.037[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.00.528.037[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.00.528.037[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.00.528.037[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.00.528.038[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.00.528.038[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.00.528.038[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.00.528.038[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.00.528.039[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.00.528.039[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.00.528.039[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.00.528.039[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.00.528.040[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.00.528.040[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.00.528.040[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.00.528.040[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.00.528.040[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.00.528.040[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.00.528.041[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.00.528.041[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.00.528.041[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.00.528.041[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.00.528.041[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.00.528.041[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.00.528.042[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.00.528.042[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.00.528.042[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.00.528.042[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.00.528.044[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.00.528.044[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.00.528.044[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.00.528.044[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.00.528.044[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.00.528.045[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.00.528.045[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.00.528.045[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.00.528.045[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.00.528.046[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size =     0.00 MiB
[34m0.00.528.049[0m [32mI [0mllama_kv_cache: size = 16384.00 MiB (262144 cells,  16 layers,  1/1 seqs), K (f16): 8192.00 MiB, V (f16): 8192.00 MiB
[34m0.00.528.049[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.00.528.049[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.00.528.051[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.00.528.055[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.00.528.055[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.00.528.055[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.00.528.055[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.00.528.056[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.00.528.056[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.00.528.056[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.00.528.056[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.00.528.056[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.00.528.057[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.00.528.057[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.00.528.057[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.00.528.057[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.00.528.057[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.00.528.058[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.00.528.058[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.00.528.058[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.00.528.058[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.00.528.058[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.00.528.058[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.00.528.059[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.00.528.059[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.00.528.059[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.00.528.059[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.00.528.059[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.00.528.060[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.00.528.060[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.00.528.060[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.00.528.060[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.00.528.060[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.00.528.061[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.00.528.061[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.00.528.061[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.00.528.061[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.00.528.061[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.00.528.061[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.00.528.062[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.00.528.062[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.00.528.062[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.00.528.062[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.00.528.062[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.00.528.063[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.00.528.063[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.00.528.063[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.00.528.063[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.00.528.063[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.00.528.063[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.00.528.064[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.00.528.064[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.00.528.064[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.00.528.064[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.00.528.064[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.00.528.065[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.00.528.065[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.00.528.065[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.00.528.065[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.00.528.065[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.00.528.065[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.00.528.066[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.00.528.066[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.00.528.066[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.00.528.066[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.00.528.066[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.00.528.067[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.00.540.341[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   149.62 MiB
[34m0.00.540.345[0m [32mI [0mllama_memory_recurrent: size =  149.62 MiB (     1 cells,  65 layers,  1 seqs  0 rs_seq), R (f32):    5.62 MiB, S (f32):  144.00 MiB
[34m0.00.540.346[0m [33mD llama_context: enumerating backends
[0m[34m0.00.540.349[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.00.540.350[0m [32mI [0msched_reserve: reserving ...
[34m0.00.540.352[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.00.545.929[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.00.545.937[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.00.545.938[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.546.571[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.00.546.572[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.00.546.572[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.547.104[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.00.547.105[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.00.547.621[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.00.547.622[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.548.531[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.549.044[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.549.562[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   824.02 MiB
[34m0.00.549.563[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   532.02 MiB
[34m0.00.549.563[0m [32mI [0msched_reserve: graph nodes  = 3704
[34m0.00.549.563[0m [32mI [0msched_reserve: graph splits = 2
[34m0.00.549.564[0m [32mI [0msched_reserve: reserve took 9.21 ms, sched copies = 1
[34m0.00.549.744[0m [32mI [0mcommon_memory_breakdown_print: | memory breakdown [MiB]                 | total    free     self   model   context   compute    unaccounted |
[34m0.00.549.745[0m [32mI [0mcommon_memory_breakdown_print: |   - SYCL0 (Intel(R) Graphics [0xe223]) | 32656 = 32358 + (33744 = 16386 +   16533 +     824) +      -33447 |
[34m0.00.549.745[0m [32mI [0mcommon_memory_breakdown_print: |   - Host                               |                   1214 =   682 +       0 +     532                |
[34m0.00.573.918[0m [32mI [0mcommon_params_fit_impl: projected to use 33744 MiB of device memory vs. 32358 MiB of free device memory
[34m0.00.573.920[0m [32mI [0mcommon_params_fit_impl: cannot meet free memory target of 1024 MiB, need to reduce device memory by 2410 MiB
[34m0.00.604.314[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.604.333[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.604.335[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.604.336[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.604.337[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.604.340[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.604.340[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.604.340[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.604.340[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.604.341[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.604.341[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.604.341[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.604.342[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.604.342[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.604.343[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.604.343[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.604.343[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.604.344[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.604.349[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.604.349[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.604.350[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.604.350[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.604.350[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.604.350[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.604.350[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.604.351[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.604.352[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.604.353[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.604.353[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.604.353[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.604.354[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.604.354[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.604.354[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.604.354[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.604.355[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.604.355[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.604.355[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.604.355[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.604.355[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.604.356[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.621.006[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.625.396[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.641.992[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.641.994[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.641.994[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.641.994[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.641.995[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.641.996[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.641.997[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.641.997[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.641.998[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.641.998[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.641.999[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.641.999[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.642.000[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.642.000[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.642.000[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.642.001[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.642.001[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.642.002[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.642.003[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.642.004[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.642.064[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32358 MiB free
[34m0.00.705.230[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.00.717.666[0m [32mI [0mload: 0 unused tokens
[34m0.00.717.675[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.00.717.675[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.00.717.675[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.00.717.675[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.00.717.676[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.00.717.676[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.00.717.676[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.00.717.676[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.00.717.677[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.00.717.677[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.00.717.888[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.00.719.057[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.00.719.122[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.00.719.290[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.00.721.324[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.00.721.651[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.00.724.730[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.00.728.958[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.00.730.095[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.00.730.963[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.00.731.624[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.00.732.517[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.00.740.546[0m [32mI [0mload: printing all EOG tokens:
[34m0.00.740.548[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.00.740.548[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.00.740.548[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.00.740.548[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.00.740.549[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.00.740.904[0m [32mI [0mload: special tokens cache size = 33
[34m0.00.789.618[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.00.789.625[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.00.789.625[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.00.789.625[0m [32mI [0mprint_info: no_alloc              = 1
[34m0.00.789.625[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.00.789.625[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.00.789.625[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.00.789.626[0m [32mI [0mprint_info: n_layer               = 65
[34m0.00.789.628[0m [32mI [0mprint_info: n_head                = 24
[34m0.00.789.629[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.00.789.629[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.00.789.630[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.00.789.630[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.00.789.630[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.00.789.630[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.00.789.631[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.00.789.632[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.00.789.632[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.00.789.633[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.00.789.634[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.00.789.634[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.00.789.634[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.00.789.634[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.00.789.634[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.00.789.634[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.00.789.635[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.00.789.635[0m [32mI [0mprint_info: n_expert              = 0
[34m0.00.789.635[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.00.789.636[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.00.789.636[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.00.789.636[0m [32mI [0mprint_info: causal attn           = 1
[34m0.00.789.636[0m [32mI [0mprint_info: pooling type          = -1
[34m0.00.789.636[0m [32mI [0mprint_info: rope type             = 40
[34m0.00.789.636[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.00.789.637[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.00.789.637[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.00.789.637[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.00.789.638[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.00.789.638[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.00.789.638[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.00.789.638[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.00.789.638[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.00.789.638[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.00.789.638[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.00.789.639[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.00.789.639[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.00.789.639[0m [32mI [0mprint_info: model type            = 27B
[34m0.00.789.639[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.00.789.640[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.00.789.640[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.00.789.640[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.00.789.640[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.00.789.641[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.00.789.641[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.00.789.641[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.00.789.641[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.00.789.641[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.00.789.641[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.00.789.641[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.00.789.641[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.00.789.641[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.00.789.642[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.00.789.642[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.00.789.642[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.00.789.642[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.00.789.642[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.00.789.642[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.00.789.642[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.00.789.642[0m [32mI [0mprint_info: max token length      = 256
[34m0.00.789.643[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = false, direct_io = false)
[34m0.00.789.690[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.690[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.690[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.690[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.690[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.690[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.691[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.691[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.691[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.691[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.691[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.691[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.691[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.691[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.691[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.692[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.692[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.692[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.692[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.692[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.692[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.692[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.692[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.701[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.702[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.702[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.702[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.702[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.702[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.702[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.703[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.703[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.703[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.703[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.703[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.703[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.703[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.703[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.703[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.703[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.704[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.704[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.704[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.704[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.704[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.704[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.704[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.704[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.704[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.705[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.705[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.705[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.705[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.705[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.705[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.705[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.705[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.706[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.706[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.706[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.706[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.706[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.706[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.706[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.706[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.707[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.789.765[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.00.789.771[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.00.789.775[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.00.789.777[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.00.789.781[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.00.789.784[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.00.789.787[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.00.789.790[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.00.789.793[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.00.789.796[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.00.789.799[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.00.789.802[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.00.789.804[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.00.789.807[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.00.789.823[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.00.789.826[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.00.789.829[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.00.789.832[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.00.789.835[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.00.789.838[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.00.789.840[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.00.789.843[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.00.789.846[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.00.789.848[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.00.789.856[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.00.789.860[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.00.789.863[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.00.789.865[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.00.789.868[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.00.789.870[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.00.789.873[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.00.789.876[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.00.789.879[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.00.789.881[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.00.789.884[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.00.789.887[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.00.789.890[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.00.789.893[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.00.789.896[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.00.789.898[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.00.789.901[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.00.789.903[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.00.789.906[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.00.789.908[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.00.789.911[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.00.789.914[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.00.789.917[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.00.789.922[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.00.789.925[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.00.789.927[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.00.789.933[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.00.789.936[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.00.789.938[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.00.789.941[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.00.789.943[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.00.789.946[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.00.789.949[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.00.789.952[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.00.789.955[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.00.789.958[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.00.789.961[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.00.789.964[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.00.789.966[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.00.789.969[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.00.789.971[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.00.789.974[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.00.789.976[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.00.789.979[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.00.789.981[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.00.789.984[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.00.789.987[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.00.789.990[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.00.789.993[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.00.789.995[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.00.789.998[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.00.790.001[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.00.790.003[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.00.790.006[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.00.790.008[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.00.790.011[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.00.790.013[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.00.790.018[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.00.790.020[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.00.790.023[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.00.790.026[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.00.790.028[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.00.790.031[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.00.790.033[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.00.790.036[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.00.790.038[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.00.790.041[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.00.790.043[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.00.790.047[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.00.790.049[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.00.790.052[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.00.790.054[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.00.790.057[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.00.790.059[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.00.790.062[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.00.790.064[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.00.790.068[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.00.790.071[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.00.790.073[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.00.790.080[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.00.790.083[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.00.790.085[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.00.790.088[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.00.790.090[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.00.790.093[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.00.790.095[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.00.790.098[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.00.790.101[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.00.790.104[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.00.790.107[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.00.790.110[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.00.790.113[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.00.790.115[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.00.790.118[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.00.790.120[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.00.790.122[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.00.790.125[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.00.790.127[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.00.790.130[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.00.790.132[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.00.790.135[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.00.790.138[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.00.790.141[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.00.790.143[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.00.790.146[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.00.790.148[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.00.790.151[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.00.790.154[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.00.790.156[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.00.790.159[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.00.790.161[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.00.790.163[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.00.790.167[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.00.790.170[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.00.790.173[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.00.790.175[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.00.790.178[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.00.790.181[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.00.790.184[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.00.790.186[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.00.790.189[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.00.790.191[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.00.790.194[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.00.790.198[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.00.790.200[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.00.790.203[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.00.790.205[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.00.790.208[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.00.790.211[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.00.790.215[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.00.790.218[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.00.790.220[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.00.790.226[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.00.790.229[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.00.790.231[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.00.790.235[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.00.790.238[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.00.790.240[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.00.790.243[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.00.790.246[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.00.790.249[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.00.790.251[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.00.790.254[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.00.790.257[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.00.790.259[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.00.790.262[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.00.790.265[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.00.790.268[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.00.790.270[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.00.790.273[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.00.790.276[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.00.790.278[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.00.790.281[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.00.790.284[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.00.790.286[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.00.790.289[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.00.790.292[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.00.790.295[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.00.790.298[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.00.790.301[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.00.790.303[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.00.790.306[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.00.790.308[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.00.790.311[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.00.790.314[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.00.790.316[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.00.790.319[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.00.790.322[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.00.790.326[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.00.790.328[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.00.790.331[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.00.790.334[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.00.790.337[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.00.790.339[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.00.790.342[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.00.790.345[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.00.790.347[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.00.790.350[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.00.790.352[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.00.790.356[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.00.790.358[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.00.790.361[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.00.790.365[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.00.790.368[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.00.790.370[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.00.790.376[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.00.790.379[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.00.790.381[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.00.790.384[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.00.790.387[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.00.790.390[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.00.790.393[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.00.790.395[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.00.790.398[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.00.790.401[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.00.790.403[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.00.790.406[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.00.790.409[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.00.790.411[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.00.790.414[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.00.790.416[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.00.790.420[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.00.790.422[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.00.790.425[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.00.790.428[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.00.790.430[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.00.790.433[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.00.790.436[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.00.790.438[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.00.790.441[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.00.790.444[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.00.790.446[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.00.790.450[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.00.790.452[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.00.790.455[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.00.790.458[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.00.790.460[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.00.790.463[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.00.790.466[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.00.790.469[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.00.790.472[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.00.790.474[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.00.790.477[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.00.790.480[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.00.790.483[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.00.790.486[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.00.790.488[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.00.790.491[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.00.790.493[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.00.790.497[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.00.790.499[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.00.790.502[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.00.790.505[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.00.790.507[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.00.790.510[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.00.790.515[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.00.790.517[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.00.790.520[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.00.790.525[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.00.790.528[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.00.790.531[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.00.790.533[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.00.790.536[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.00.790.539[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.00.790.541[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.00.790.544[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.00.790.548[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.00.790.550[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.00.790.553[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.00.790.555[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.00.790.558[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.00.790.560[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.00.790.563[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.00.790.566[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.00.790.568[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.00.790.571[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.00.790.573[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.00.790.577[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.00.790.579[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.00.790.582[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.00.790.585[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.00.790.588[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.00.790.591[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.00.790.593[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.00.790.596[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.00.790.599[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.00.790.601[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.00.790.604[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.00.790.607[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.00.790.610[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.00.790.612[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.00.790.615[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.00.790.618[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.00.790.620[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.00.790.623[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.00.790.625[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.00.790.628[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.00.790.631[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.00.790.633[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.00.790.636[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.00.790.639[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.00.790.642[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.00.790.644[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.00.790.647[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.00.790.649[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.00.790.652[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.00.790.655[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.00.790.658[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.00.790.662[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.00.790.665[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.00.790.668[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.00.790.674[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.00.790.677[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.00.790.679[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.00.790.682[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.00.790.684[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.00.790.687[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.00.790.690[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.00.790.692[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.00.790.695[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.00.790.697[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.00.790.700[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.00.790.703[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.00.790.706[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.00.790.708[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.00.790.711[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.00.790.714[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.00.790.716[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.00.790.719[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.00.790.721[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.00.790.724[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.00.790.726[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.00.790.729[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.00.790.732[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.00.790.735[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.00.790.738[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.00.790.740[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.00.790.743[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.00.790.745[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.00.790.748[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.00.790.750[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.00.790.753[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.00.790.756[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.00.790.758[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.00.790.761[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.00.790.764[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.00.790.767[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.00.790.770[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.00.790.773[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.00.790.775[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.00.790.778[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.00.790.781[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.00.790.783[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.00.790.786[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.00.790.788[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.00.790.792[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.00.790.794[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.00.790.797[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.00.790.799[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.00.790.802[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.00.790.805[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.00.790.808[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.00.790.811[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.00.790.814[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.00.790.819[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.00.790.822[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.00.790.826[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.00.790.828[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.00.790.831[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.00.790.834[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.00.790.836[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.00.790.839[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.00.790.842[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.00.790.844[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.00.790.847[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.00.790.853[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.00.790.856[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.00.790.859[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.00.790.862[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.00.790.864[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.00.790.867[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.00.790.870[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.00.790.872[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.00.790.875[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.00.790.878[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.00.790.880[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.00.790.883[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.00.790.886[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.00.790.890[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.00.790.893[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.00.790.895[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.00.790.898[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.00.790.901[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.00.790.904[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.00.790.906[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.00.790.909[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.00.790.912[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.00.790.914[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.00.790.917[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.00.790.921[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.00.790.924[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.00.790.927[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.00.790.929[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.00.790.932[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.00.790.935[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.00.790.937[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.00.790.940[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.00.790.943[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.00.790.946[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.00.790.948[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.00.790.951[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.00.790.955[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.00.790.957[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.00.790.960[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.00.790.964[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.00.790.967[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.00.790.970[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.00.790.976[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.00.790.979[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.00.790.981[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.00.790.984[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.00.790.987[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.00.790.992[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.00.790.995[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.00.790.997[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.00.791.000[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.00.791.003[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.00.791.006[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.00.791.008[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.00.791.011[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.00.791.014[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.00.791.016[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.00.791.019[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.00.791.023[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.00.791.025[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.00.791.028[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.00.791.031[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.00.791.034[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.00.791.037[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.00.791.039[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.00.791.042[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.00.791.045[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.00.791.048[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.00.791.050[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.00.791.054[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.00.791.057[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.00.791.059[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.00.791.062[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.00.791.065[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.00.791.068[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.00.791.070[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.00.791.073[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.00.791.076[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.00.791.079[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.00.791.081[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.00.791.085[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.00.791.088[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.00.791.091[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.00.791.093[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.00.791.096[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.00.791.099[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.00.791.102[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.00.791.104[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.00.791.107[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.00.791.110[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.00.791.113[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.00.791.116[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.00.791.120[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.00.791.123[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.00.791.126[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.00.791.132[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.00.791.135[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.00.791.138[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.00.791.141[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.00.791.143[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.00.791.146[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.00.791.149[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.00.791.153[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.00.791.156[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.00.791.158[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.00.791.161[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.00.791.164[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.00.791.167[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.00.791.169[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.00.791.172[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.00.791.175[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.00.791.177[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.00.791.180[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.00.791.184[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.00.791.186[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.00.791.189[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.00.791.192[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.00.791.195[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.00.791.198[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.00.791.201[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.00.791.203[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.00.791.206[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.00.791.209[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.00.791.211[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.00.791.214[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.00.791.218[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.00.791.220[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.00.791.223[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.00.791.226[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.00.791.229[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.00.791.232[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.00.791.235[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.00.791.238[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.00.791.241[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.00.791.244[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.00.791.246[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.00.791.250[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.00.791.253[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.00.791.256[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.00.791.259[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.00.791.262[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.00.791.264[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.00.791.267[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.00.791.270[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.00.791.273[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.00.791.277[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.00.791.280[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.00.791.284[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.00.791.290[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.00.791.293[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.00.791.296[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.00.791.299[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.00.791.302[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.00.791.305[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.00.791.308[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.00.791.311[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.00.791.314[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.00.791.317[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.00.791.321[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.00.791.324[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.00.791.327[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.00.791.329[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.00.791.332[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.00.791.335[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.00.791.338[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.00.791.341[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.00.791.344[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.00.791.347[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.00.791.350[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.00.791.354[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.00.791.357[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.00.791.360[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.00.791.363[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.00.791.366[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.00.791.369[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.00.791.372[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.00.791.375[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.00.791.378[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.00.791.381[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.00.791.383[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.00.791.387[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.00.791.390[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.00.791.393[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.00.791.396[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.00.791.399[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.00.791.402[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.00.791.405[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.00.791.408[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.00.791.411[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.00.791.413[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.00.791.416[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.00.791.420[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.00.791.423[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.00.791.426[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.00.791.429[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.00.791.432[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.00.791.435[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.00.791.438[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.00.791.442[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.00.791.445[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.00.791.448[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.00.791.454[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.00.791.457[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.00.791.461[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.00.791.464[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.00.791.467[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.00.791.470[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.00.791.473[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.00.791.476[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.00.791.479[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.00.791.482[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.00.791.485[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.00.791.488[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.00.791.491[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.00.791.494[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.00.791.497[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.00.791.500[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.00.791.503[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.00.791.506[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.00.791.509[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.00.791.512[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.00.791.515[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.00.791.518[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.00.791.521[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.00.791.524[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.00.791.528[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.00.791.531[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.00.791.534[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.00.791.536[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.00.791.539[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.00.791.542[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.00.791.545[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.00.791.548[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.00.791.551[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.00.791.554[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.00.791.557[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.00.791.561[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.00.791.564[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.00.791.567[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.00.791.570[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.00.791.573[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.00.791.575[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.00.791.578[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.00.791.581[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.00.791.584[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.00.791.587[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.00.791.590[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.00.791.593[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.00.791.596[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.00.791.599[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.00.791.602[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.00.791.606[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.00.791.609[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.00.791.612[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.00.791.618[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.00.791.621[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.00.791.624[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.00.791.626[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.00.791.630[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.00.791.633[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.00.791.636[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.00.791.639[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.00.791.642[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.00.791.645[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.00.791.648[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.00.791.651[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.00.791.654[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.00.791.656[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.00.791.659[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.00.791.663[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.00.791.666[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.00.791.669[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.00.791.672[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.00.791.675[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.00.791.677[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.00.791.680[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.00.791.683[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.00.791.686[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.00.791.689[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.00.791.692[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.00.791.696[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.00.791.699[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.00.791.702[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.00.791.705[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.00.791.708[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.00.791.711[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.00.791.714[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.00.791.717[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.00.791.720[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.00.791.723[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.00.791.726[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.00.791.729[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.00.791.733[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.00.791.736[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.00.791.739[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.00.791.741[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.00.791.744[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.00.791.747[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.00.791.750[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.00.791.753[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.00.791.756[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.00.791.759[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.00.791.762[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.00.791.766[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.00.791.770[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.00.791.773[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.00.791.775[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.00.791.782[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.00.791.785[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.00.791.788[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.00.791.791[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.00.791.793[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.00.791.796[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.00.791.799[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.00.791.803[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.00.791.806[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.00.791.809[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.00.791.812[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.00.791.815[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.00.791.844[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.00.791.847[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.00.791.852[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.00.791.856[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.00.791.859[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.00.791.862[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.00.791.866[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.00.791.869[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.00.791.872[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.00.791.875[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.00.791.878[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.00.791.881[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.00.791.885[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.00.791.888[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.00.791.891[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.00.791.894[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.00.791.897[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.00.791.901[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.00.791.908[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.00.791.912[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.00.791.915[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.00.791.918[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.00.791.921[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.00.791.925[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.00.791.928[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.00.791.931[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.00.791.934[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.00.791.938[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.00.791.942[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.00.791.945[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.00.791.948[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.00.791.951[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.00.791.954[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.00.791.957[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.00.791.961[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.00.791.964[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.00.791.967[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.00.791.970[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.00.791.975[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.00.791.979[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.00.791.982[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.00.791.989[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.00.791.992[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.00.791.995[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.00.791.999[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.00.792.002[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.00.792.005[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.00.792.008[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.00.792.011[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.00.792.014[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.00.792.018[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.00.792.021[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.00.792.024[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.00.792.027[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.00.792.030[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.00.792.034[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.00.792.037[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.00.792.040[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.00.792.043[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.00.792.046[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.00.792.049[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.00.792.052[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.00.792.056[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.00.792.059[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.00.792.062[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.00.792.066[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.00.792.069[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.00.792.072[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.00.792.075[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.00.792.078[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.00.792.081[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.00.792.084[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.00.792.087[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.00.792.091[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.00.792.094[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.00.792.098[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.00.792.101[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.00.792.104[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.00.792.107[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.00.792.110[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.00.792.113[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.00.792.116[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.00.792.119[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.00.792.123[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.00.792.126[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.00.792.130[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.00.792.133[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.00.792.136[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.00.792.139[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.00.792.142[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.00.792.145[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.00.792.149[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.00.792.153[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.00.792.156[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.00.792.162[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.00.792.167[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.00.792.170[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.00.792.173[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.00.792.176[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.00.792.179[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.00.792.183[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.00.792.186[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.00.792.189[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.00.792.192[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.00.792.196[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.00.792.199[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.00.792.203[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.00.792.206[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.00.792.209[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.00.792.212[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.00.792.215[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.00.792.218[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.00.792.221[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.00.792.224[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.00.792.227[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.00.792.231[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.00.792.234[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.00.792.238[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.00.792.242[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.00.792.245[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.00.792.248[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.00.792.251[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.00.792.255[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.00.792.258[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.00.792.262[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.00.792.265[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.00.792.268[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.00.792.271[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.00.792.275[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.00.792.279[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.00.792.282[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.00.792.285[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.00.792.289[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.00.792.292[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.00.792.295[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.00.792.298[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.00.792.301[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.00.792.304[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.00.792.308[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.00.792.311[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.00.792.315[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.00.792.318[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.00.792.322[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.00.792.325[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.00.792.330[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.00.792.333[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.00.792.337[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.00.792.344[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.00.792.348[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.00.792.351[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.00.792.355[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.00.792.359[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.00.792.362[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.00.792.366[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.00.792.370[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.00.792.375[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.00.792.379[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.00.792.382[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.00.792.390[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.00.792.394[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.00.792.398[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.00.792.401[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.00.792.406[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.00.792.409[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.00.792.414[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.00.792.417[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.00.792.421[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.00.792.429[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.00.793.526[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.00.793.603[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.00.793.604[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.00.793.604[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.00.793.605[0m [32mI [0mload_tensors:          CPU model buffer size =     0.00 MiB
[34m0.00.793.605[0m [32mI [0mload_tensors:        SYCL0 model buffer size =     0.00 MiB
[34m0.00.796.172[0m [32mI [0mllama_context: constructing llama_context
[34m0.00.796.173[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.00.796.173[0m [32mI [0mllama_context: n_ctx         = 4096
[34m0.00.796.173[0m [32mI [0mllama_context: n_ctx_seq     = 4096
[34m0.00.796.173[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.00.796.173[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.00.796.174[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.00.796.174[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.00.796.174[0m [32mI [0mllama_context: kv_unified    = false
[34m0.00.796.175[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.00.796.175[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.00.796.175[0m [32mI [0mllama_context: n_rs_seq      = 0
[34m0.00.796.176[0m [35mW llama_context: n_ctx_seq (4096) < n_ctx_train (262144) -- the full capacity of the model will not be utilized
[0m[34m0.00.796.181[0m [33mD set_abort_callback: call
[0m[34m0.00.796.221[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.00.796.241[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.00.796.241[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.00.796.242[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.00.796.242[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.00.796.245[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.00.796.245[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.00.796.245[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.00.796.245[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.00.796.246[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.00.796.246[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.00.796.246[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.00.796.246[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.00.796.247[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.00.796.247[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.00.796.247[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.00.796.247[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.00.796.248[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.00.796.248[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.00.796.257[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.00.796.258[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.00.796.259[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.00.796.259[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.00.796.259[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.00.796.259[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.00.796.259[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.00.796.260[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.00.796.260[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.00.796.260[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.00.796.260[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.00.796.260[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.00.796.260[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.00.796.260[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.00.796.261[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.00.796.261[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.00.796.261[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.00.796.261[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.00.796.262[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.00.796.262[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.00.796.262[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.00.796.262[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.00.796.263[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.00.796.263[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.00.796.263[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.00.796.263[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.00.796.263[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.00.796.264[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.00.796.264[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.00.796.264[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.00.796.264[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.00.796.264[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.00.796.264[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.00.796.264[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.00.796.265[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.00.796.265[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.00.796.265[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.00.796.265[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.00.796.266[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.00.796.267[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.00.796.267[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.00.796.267[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.00.796.267[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.00.796.267[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.00.796.267[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.00.796.268[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.00.796.268[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.00.796.269[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size =     0.00 MiB
[34m0.00.796.270[0m [32mI [0mllama_kv_cache: size =  256.00 MiB (  4096 cells,  16 layers,  1/1 seqs), K (f16):  128.00 MiB, V (f16):  128.00 MiB
[34m0.00.796.271[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.00.796.271[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.00.796.272[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.00.796.273[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.00.796.273[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.00.796.274[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.00.796.274[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.00.796.274[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.00.796.274[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.00.796.275[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.00.796.276[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.00.796.276[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.00.796.276[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.00.796.276[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.00.796.276[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.00.796.277[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.00.796.277[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.00.796.277[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.00.796.277[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.00.796.277[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.00.796.278[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.00.796.278[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.00.796.278[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.00.796.278[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.00.796.278[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.00.796.278[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.00.796.279[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.00.796.279[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.00.796.279[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.00.796.279[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.00.796.279[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.00.796.279[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.00.796.280[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.00.796.280[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.00.796.280[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.00.796.280[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.00.796.280[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.00.796.281[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.00.796.281[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.00.796.281[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.00.796.282[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.00.796.282[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.00.796.282[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.00.796.282[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.00.796.282[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.00.796.282[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.00.796.283[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.00.796.283[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.00.796.283[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.00.796.283[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.00.796.283[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.00.796.284[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.00.796.284[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.00.796.284[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.00.796.284[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.00.796.284[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.00.796.284[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.00.796.285[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.00.796.285[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.00.796.285[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.00.796.285[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.00.796.285[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.00.796.285[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.00.796.286[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.00.796.286[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.00.796.287[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.00.796.287[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.00.797.291[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   149.62 MiB
[34m0.00.797.294[0m [32mI [0mllama_memory_recurrent: size =  149.62 MiB (     1 cells,  65 layers,  1 seqs  0 rs_seq), R (f32):    5.62 MiB, S (f32):  144.00 MiB
[34m0.00.797.294[0m [33mD llama_context: enumerating backends
[0m[34m0.00.797.295[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.00.797.295[0m [32mI [0msched_reserve: reserving ...
[34m0.00.797.296[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.00.803.486[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.00.803.490[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.00.803.491[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.804.078[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.00.804.079[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.00.804.079[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.804.625[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.00.804.626[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.00.805.166[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.00.805.167[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.806.312[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.806.873[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.807.387[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   513.02 MiB
[34m0.00.807.389[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =    28.02 MiB
[34m0.00.807.389[0m [32mI [0msched_reserve: graph nodes  = 3704
[34m0.00.807.389[0m [32mI [0msched_reserve: graph splits = 2
[34m0.00.807.389[0m [32mI [0msched_reserve: reserve took 10.09 ms, sched copies = 1
[34m0.00.807.536[0m [32mI [0mcommon_memory_breakdown_print: | memory breakdown [MiB]                 | total    free     self   model   context   compute    unaccounted |
[34m0.00.807.537[0m [32mI [0mcommon_memory_breakdown_print: |   - SYCL0 (Intel(R) Graphics [0xe223]) | 32656 = 32358 + (17305 = 16386 +     405 +     513) +      -17008 |
[34m0.00.807.538[0m [32mI [0mcommon_memory_breakdown_print: |   - Host                               |                    710 =   682 +       0 +      28                |
[34m0.00.831.209[0m [32mI [0mcommon_params_fit_impl: context size reduced from 262144 to 224256 -> need 2413 MiB less memory in total
[34m0.00.831.211[0m [32mI [0mcommon_params_fit_impl: entire model can be fit by reducing context
[34m0.00.831.211[0m [32mI [0mcommon_fit_params: successfully fit params to free device memory
[34m0.00.831.213[0m [32mI [0mcommon_fit_params: fitting params to free memory took 0.55 seconds
[34m0.00.861.586[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.861.604[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.861.607[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.861.607[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.861.608[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.861.609[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.861.610[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.861.610[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.861.610[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.861.610[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.861.611[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.861.611[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.861.612[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.861.612[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.861.613[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.861.613[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.861.613[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.861.614[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.861.618[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.861.618[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.861.618[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.861.619[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.861.619[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.861.619[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.861.619[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.861.621[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.861.622[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.861.622[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.861.623[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.861.623[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.861.623[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.861.624[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.861.624[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.861.624[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.861.624[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.861.624[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.861.625[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.861.625[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.861.625[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.861.625[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.878.256[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.882.812[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.899.096[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.899.098[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.899.098[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.899.099[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.899.099[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.899.101[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.899.101[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.899.101[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.899.102[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.899.102[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.899.103[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.899.103[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.899.104[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.899.104[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.899.104[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.899.104[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.899.104[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.899.105[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.899.106[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.899.107[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.899.163[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32358 MiB free
[34m0.00.960.302[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.00.972.731[0m [32mI [0mload: 0 unused tokens
[34m0.00.972.738[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.00.972.739[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.00.972.739[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.00.972.739[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.00.972.739[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.00.972.740[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.00.972.740[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.00.972.740[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.00.972.740[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.00.972.741[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.00.972.990[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.00.974.144[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.00.974.210[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.00.974.377[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.00.976.449[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.00.976.782[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.00.979.865[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.00.984.126[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.00.985.267[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.00.986.140[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.00.986.797[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.00.987.650[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.00.995.808[0m [32mI [0mload: printing all EOG tokens:
[34m0.00.995.811[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.00.995.811[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.00.995.811[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.00.995.812[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.00.995.812[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.00.996.154[0m [32mI [0mload: special tokens cache size = 33
[34m0.01.042.881[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.01.042.889[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.01.042.889[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.01.042.889[0m [32mI [0mprint_info: no_alloc              = 0
[34m0.01.042.889[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.01.042.889[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.01.042.890[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.01.042.890[0m [32mI [0mprint_info: n_layer               = 65
[34m0.01.042.892[0m [32mI [0mprint_info: n_head                = 24
[34m0.01.042.893[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.01.042.893[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.01.042.893[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.01.042.894[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.01.042.894[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.01.042.894[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.01.042.895[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.01.042.895[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.01.042.896[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.01.042.897[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.01.042.897[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.01.042.898[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.01.042.898[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.01.042.898[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.01.042.898[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.01.042.898[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.01.042.899[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.01.042.899[0m [32mI [0mprint_info: n_expert              = 0
[34m0.01.042.899[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.01.042.899[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.01.042.899[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.01.042.899[0m [32mI [0mprint_info: causal attn           = 1
[34m0.01.042.899[0m [32mI [0mprint_info: pooling type          = -1
[34m0.01.042.900[0m [32mI [0mprint_info: rope type             = 40
[34m0.01.042.900[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.01.042.900[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.01.042.901[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.01.042.901[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.01.042.901[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.01.042.901[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.01.042.901[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.01.042.902[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.01.042.902[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.01.042.902[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.01.042.902[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.01.042.902[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.01.042.902[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.01.042.903[0m [32mI [0mprint_info: model type            = 27B
[34m0.01.042.903[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.01.042.903[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.01.042.904[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.01.042.904[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.01.042.904[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.01.042.904[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.01.042.904[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.01.042.904[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.01.042.905[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.01.042.905[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.01.042.905[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.01.042.905[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.01.042.905[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.01.042.905[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.01.042.905[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.01.042.905[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.01.042.905[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.01.042.906[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.01.042.906[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.01.042.906[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.01.042.906[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.01.042.906[0m [32mI [0mprint_info: max token length      = 256
[34m0.01.042.906[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = true, direct_io = false)
[34m0.01.042.952[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.952[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.952[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.952[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.953[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.953[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.953[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.953[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.953[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.953[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.953[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.953[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.953[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.954[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.954[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.954[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.954[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.954[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.954[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.954[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.954[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.954[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.955[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.955[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.955[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.955[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.955[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.955[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.955[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.955[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.955[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.955[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.956[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.956[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.956[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.956[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.956[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.956[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.956[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.956[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.956[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.957[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.957[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.957[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.957[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.957[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.957[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.957[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.957[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.957[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.958[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.958[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.958[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.958[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.958[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.958[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.958[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.958[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.958[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.959[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.959[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.959[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.959[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.959[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.959[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.959[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.042.977[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.01.042.981[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.01.042.983[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.01.042.986[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.01.042.990[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.01.042.992[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.01.042.995[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.01.042.999[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.01.043.002[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.01.043.005[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.01.043.007[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.01.043.010[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.01.043.013[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.01.043.015[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.01.043.018[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.01.043.020[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.01.043.023[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.01.043.026[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.01.043.029[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.01.043.031[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.01.043.034[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.01.043.037[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.01.043.039[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.01.043.042[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.01.043.044[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.01.043.047[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.01.043.049[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.01.043.052[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.01.043.054[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.01.043.057[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.01.043.059[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.01.043.062[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.01.043.065[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.01.043.068[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.01.043.070[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.01.043.073[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.01.043.075[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.01.043.078[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.01.043.080[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.01.043.083[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.01.043.086[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.01.043.088[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.01.043.091[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.01.043.093[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.01.043.096[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.01.043.098[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.01.043.101[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.01.043.105[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.01.043.108[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.01.043.110[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.01.043.116[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.01.043.118[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.01.043.121[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.01.043.123[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.01.043.126[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.01.043.128[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.01.043.131[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.01.043.134[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.01.043.136[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.01.043.139[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.01.043.142[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.01.043.144[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.01.043.147[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.01.043.149[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.01.043.151[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.01.043.154[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.01.043.156[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.01.043.159[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.01.043.161[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.01.043.164[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.01.043.166[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.01.043.169[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.01.043.171[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.01.043.174[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.01.043.177[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.01.043.179[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.01.043.182[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.01.043.184[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.01.043.186[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.01.043.189[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.01.043.191[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.01.043.194[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.01.043.196[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.01.043.199[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.01.043.201[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.01.043.204[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.01.043.206[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.01.043.209[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.01.043.211[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.01.043.214[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.01.043.216[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.01.043.219[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.01.043.221[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.01.043.224[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.01.043.226[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.01.043.228[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.01.043.231[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.01.043.233[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.01.043.236[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.01.043.239[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.01.043.242[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.01.043.245[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.01.043.248[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.01.043.253[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.01.043.256[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.01.043.258[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.01.043.261[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.01.043.263[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.01.043.266[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.01.043.270[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.01.043.272[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.01.043.275[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.01.043.277[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.01.043.280[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.01.043.282[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.01.043.285[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.01.043.287[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.01.043.290[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.01.043.292[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.01.043.294[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.01.043.297[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.01.043.299[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.01.043.302[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.01.043.304[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.01.043.307[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.01.043.310[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.01.043.312[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.01.043.315[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.01.043.317[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.01.043.319[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.01.043.322[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.01.043.324[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.01.043.327[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.01.043.330[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.01.043.333[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.01.043.335[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.01.043.338[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.01.043.341[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.01.043.344[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.01.043.347[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.01.043.350[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.01.043.353[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.01.043.356[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.01.043.358[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.01.043.362[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.01.043.365[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.01.043.368[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.01.043.370[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.01.043.373[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.01.043.375[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.01.043.378[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.01.043.381[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.01.043.384[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.01.043.387[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.01.043.390[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.01.043.392[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.01.043.398[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.01.043.401[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.01.043.404[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.01.043.406[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.01.043.409[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.01.043.411[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.01.043.414[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.01.043.417[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.01.043.420[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.01.043.423[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.01.043.426[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.01.043.428[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.01.043.431[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.01.043.434[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.01.043.437[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.01.043.439[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.01.043.442[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.01.043.445[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.01.043.447[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.01.043.450[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.01.043.453[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.01.043.456[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.01.043.458[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.01.043.461[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.01.043.464[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.01.043.467[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.01.043.469[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.01.043.472[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.01.043.475[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.01.043.478[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.01.043.480[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.01.043.483[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.01.043.485[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.01.043.488[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.01.043.491[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.01.043.494[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.01.043.497[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.01.043.500[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.01.043.503[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.01.043.506[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.01.043.508[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.01.043.511[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.01.043.514[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.01.043.516[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.01.043.519[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.01.043.522[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.01.043.525[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.01.043.527[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.01.043.530[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.01.043.533[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.01.043.537[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.01.043.539[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.01.043.542[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.01.043.548[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.01.043.551[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.01.043.554[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.01.043.556[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.01.043.559[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.01.043.562[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.01.043.564[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.01.043.567[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.01.043.570[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.01.043.573[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.01.043.576[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.01.043.578[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.01.043.581[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.01.043.584[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.01.043.587[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.01.043.589[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.01.043.592[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.01.043.595[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.01.043.597[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.01.043.600[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.01.043.603[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.01.043.606[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.01.043.608[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.01.043.611[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.01.043.614[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.01.043.617[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.01.043.619[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.01.043.622[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.01.043.625[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.01.043.627[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.01.043.630[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.01.043.633[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.01.043.635[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.01.043.638[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.01.043.641[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.01.043.644[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.01.043.647[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.01.043.649[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.01.043.652[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.01.043.655[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.01.043.657[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.01.043.660[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.01.043.663[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.01.043.666[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.01.043.669[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.01.043.671[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.01.043.674[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.01.043.677[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.01.043.679[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.01.043.682[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.01.043.686[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.01.043.689[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.01.043.691[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.01.043.697[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.01.043.700[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.01.043.702[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.01.043.705[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.01.043.708[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.01.043.710[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.01.043.713[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.01.043.716[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.01.043.719[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.01.043.721[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.01.043.724[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.01.043.727[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.01.043.730[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.01.043.732[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.01.043.735[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.01.043.738[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.01.043.740[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.01.043.743[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.01.043.746[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.01.043.748[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.01.043.751[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.01.043.754[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.01.043.757[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.01.043.760[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.01.043.763[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.01.043.765[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.01.043.768[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.01.043.771[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.01.043.773[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.01.043.776[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.01.043.779[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.01.043.781[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.01.043.784[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.01.043.787[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.01.043.789[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.01.043.792[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.01.043.795[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.01.043.798[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.01.043.800[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.01.043.803[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.01.043.806[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.01.043.809[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.01.043.811[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.01.043.814[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.01.043.817[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.01.043.820[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.01.043.822[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.01.043.825[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.01.043.828[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.01.043.831[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.01.043.835[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.01.043.838[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.01.043.840[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.01.043.846[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.01.043.849[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.01.043.856[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.01.043.859[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.01.043.861[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.01.043.864[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.01.043.867[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.01.043.870[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.01.043.872[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.01.043.875[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.01.043.878[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.01.043.881[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.01.043.883[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.01.043.886[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.01.043.888[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.01.043.891[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.01.043.894[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.01.043.896[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.01.043.899[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.01.043.902[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.01.043.904[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.01.043.907[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.01.043.910[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.01.043.912[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.01.043.915[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.01.043.918[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.01.043.920[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.01.043.923[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.01.043.926[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.01.043.929[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.01.043.931[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.01.043.934[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.01.043.936[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.01.043.939[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.01.043.942[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.01.043.945[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.01.043.947[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.01.043.950[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.01.043.952[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.01.043.957[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.01.043.960[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.01.043.962[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.01.043.965[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.01.043.968[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.01.043.970[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.01.043.973[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.01.043.975[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.01.043.978[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.01.043.980[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.01.043.983[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.01.043.987[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.01.043.989[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.01.043.992[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.01.043.998[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.01.044.001[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.01.044.003[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.01.044.006[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.01.044.009[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.01.044.011[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.01.044.014[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.01.044.017[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.01.044.019[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.01.044.022[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.01.044.025[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.01.044.028[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.01.044.031[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.01.044.033[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.01.044.036[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.01.044.038[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.01.044.041[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.01.044.044[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.01.044.046[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.01.044.049[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.01.044.052[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.01.044.055[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.01.044.058[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.01.044.061[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.01.044.064[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.01.044.067[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.01.044.069[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.01.044.072[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.01.044.075[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.01.044.078[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.01.044.081[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.01.044.084[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.01.044.086[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.01.044.089[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.01.044.092[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.01.044.095[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.01.044.098[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.01.044.101[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.01.044.104[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.01.044.107[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.01.044.109[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.01.044.112[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.01.044.115[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.01.044.118[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.01.044.121[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.01.044.124[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.01.044.127[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.01.044.129[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.01.044.132[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.01.044.135[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.01.044.139[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.01.044.142[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.01.044.145[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.01.044.150[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.01.044.153[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.01.044.156[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.01.044.159[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.01.044.162[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.01.044.165[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.01.044.167[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.01.044.170[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.01.044.173[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.01.044.176[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.01.044.179[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.01.044.182[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.01.044.184[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.01.044.187[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.01.044.190[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.01.044.193[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.01.044.195[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.01.044.198[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.01.044.201[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.01.044.204[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.01.044.206[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.01.044.209[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.01.044.212[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.01.044.215[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.01.044.218[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.01.044.221[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.01.044.224[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.01.044.226[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.01.044.229[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.01.044.232[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.01.044.235[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.01.044.237[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.01.044.240[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.01.044.243[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.01.044.246[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.01.044.249[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.01.044.251[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.01.044.254[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.01.044.257[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.01.044.260[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.01.044.263[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.01.044.265[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.01.044.268[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.01.044.271[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.01.044.274[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.01.044.276[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.01.044.279[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.01.044.282[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.01.044.285[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.01.044.287[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.01.044.291[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.01.044.294[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.01.044.297[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.01.044.303[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.01.044.306[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.01.044.308[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.01.044.311[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.01.044.314[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.01.044.317[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.01.044.320[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.01.044.322[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.01.044.325[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.01.044.328[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.01.044.331[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.01.044.334[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.01.044.336[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.01.044.339[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.01.044.342[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.01.044.345[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.01.044.347[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.01.044.350[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.01.044.353[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.01.044.356[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.01.044.359[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.01.044.362[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.01.044.365[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.01.044.367[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.01.044.370[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.01.044.373[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.01.044.376[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.01.044.378[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.01.044.381[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.01.044.384[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.01.044.387[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.01.044.389[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.01.044.392[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.01.044.395[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.01.044.398[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.01.044.401[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.01.044.404[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.01.044.407[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.01.044.409[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.01.044.412[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.01.044.415[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.01.044.418[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.01.044.421[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.01.044.424[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.01.044.427[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.01.044.430[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.01.044.433[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.01.044.436[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.01.044.439[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.01.044.442[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.01.044.446[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.01.044.449[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.01.044.452[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.01.044.458[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.01.044.461[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.01.044.464[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.01.044.467[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.01.044.470[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.01.044.473[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.01.044.476[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.01.044.479[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.01.044.482[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.01.044.485[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.01.044.488[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.01.044.491[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.01.044.494[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.01.044.497[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.01.044.500[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.01.044.503[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.01.044.506[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.01.044.508[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.01.044.511[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.01.044.514[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.01.044.517[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.01.044.520[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.01.044.523[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.01.044.526[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.01.044.529[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.01.044.532[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.01.044.535[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.01.044.538[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.01.044.541[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.01.044.544[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.01.044.547[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.01.044.549[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.01.044.552[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.01.044.555[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.01.044.558[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.01.044.561[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.01.044.564[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.01.044.567[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.01.044.570[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.01.044.573[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.01.044.576[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.01.044.579[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.01.044.582[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.01.044.584[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.01.044.587[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.01.044.590[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.01.044.594[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.01.044.597[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.01.044.600[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.01.044.603[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.01.044.607[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.01.044.610[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.01.044.613[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.01.044.619[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.01.044.622[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.01.044.625[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.01.044.628[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.01.044.631[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.01.044.634[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.01.044.637[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.01.044.640[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.01.044.643[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.01.044.646[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.01.044.649[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.01.044.652[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.01.044.655[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.01.044.657[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.01.044.660[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.01.044.663[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.01.044.666[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.01.044.669[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.01.044.672[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.01.044.675[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.01.044.678[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.01.044.681[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.01.044.684[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.01.044.687[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.01.044.690[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.01.044.692[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.01.044.695[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.01.044.698[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.01.044.701[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.01.044.704[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.01.044.707[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.01.044.710[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.01.044.713[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.01.044.716[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.01.044.719[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.01.044.721[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.01.044.724[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.01.044.727[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.01.044.730[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.01.044.733[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.01.044.736[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.01.044.739[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.01.044.742[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.01.044.745[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.01.044.748[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.01.044.750[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.01.044.753[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.01.044.756[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.01.044.759[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.01.044.762[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.01.044.766[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.01.044.769[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.01.044.772[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.01.044.778[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.01.044.781[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.01.044.784[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.01.044.787[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.01.044.790[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.01.044.793[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.01.044.796[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.01.044.799[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.01.044.802[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.01.044.805[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.01.044.808[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.01.044.811[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.01.044.814[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.01.044.817[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.01.044.820[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.01.044.823[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.01.044.826[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.01.044.829[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.01.044.832[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.01.044.835[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.01.044.838[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.01.044.841[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.01.044.844[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.01.044.847[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.01.044.850[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.01.044.855[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.01.044.858[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.01.044.861[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.01.044.863[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.01.044.866[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.01.044.869[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.01.044.872[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.01.044.875[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.01.044.878[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.01.044.881[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.01.044.884[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.01.044.887[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.01.044.890[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.01.044.893[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.01.044.896[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.01.044.899[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.01.044.902[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.01.044.904[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.01.044.907[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.01.044.910[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.01.044.913[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.01.044.916[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.01.044.919[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.01.044.922[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.01.044.925[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.01.044.929[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.01.044.932[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.01.044.935[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.01.044.941[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.01.044.944[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.01.044.947[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.01.044.950[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.01.044.952[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.01.044.955[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.01.044.958[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.01.044.961[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.01.044.964[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.01.044.967[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.01.044.970[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.01.044.973[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.01.044.976[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.01.044.979[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.01.044.982[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.01.044.985[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.01.044.988[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.01.044.991[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.01.044.994[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.01.044.996[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.01.044.999[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.01.045.003[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.01.045.006[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.01.045.010[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.01.045.013[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.01.045.016[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.01.045.019[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.01.045.022[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.01.045.025[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.01.045.028[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.01.045.031[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.01.045.034[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.01.045.037[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.01.045.040[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.01.045.043[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.01.045.046[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.01.045.049[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.01.045.052[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.01.045.055[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.01.045.059[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.01.045.062[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.01.045.065[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.01.045.068[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.01.045.071[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.01.045.074[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.01.045.077[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.01.045.080[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.01.045.083[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.01.045.086[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.01.045.089[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.01.045.093[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.01.045.096[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.01.045.099[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.01.045.106[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.01.045.109[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.01.045.112[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.01.045.115[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.01.045.118[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.01.045.121[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.01.045.124[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.01.045.127[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.01.045.130[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.01.045.134[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.01.045.137[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.01.045.140[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.01.045.143[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.01.045.146[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.01.045.149[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.01.045.152[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.01.045.155[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.01.045.158[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.01.045.161[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.01.045.164[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.01.045.167[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.01.045.170[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.01.045.173[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.01.045.176[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.01.045.180[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.01.045.183[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.01.045.186[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.01.045.189[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.01.045.192[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.01.045.196[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.01.045.199[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.01.045.202[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.01.045.205[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.01.045.208[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.01.045.211[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.01.045.214[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.01.045.217[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.01.045.220[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.01.045.223[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.01.045.226[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.01.045.229[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.01.045.232[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.01.045.235[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.01.045.238[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.01.045.241[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.01.045.244[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.01.045.248[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.01.045.251[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.01.045.254[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.01.045.258[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.01.045.262[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.01.045.265[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.01.045.268[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.01.045.275[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.01.045.278[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.01.045.281[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.01.045.284[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.01.045.287[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.01.045.290[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.01.045.293[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.01.045.296[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.01.045.299[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.01.045.302[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.01.045.305[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.01.045.308[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.01.045.311[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.01.045.314[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.01.045.318[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.01.045.321[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.01.045.324[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.01.045.327[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.01.045.330[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.01.045.333[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.01.045.336[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.01.045.339[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.01.045.342[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.01.045.345[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.01.045.348[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.01.045.351[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.01.045.355[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.01.045.358[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.01.045.361[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.01.045.364[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.01.045.367[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.01.045.370[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.01.045.373[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.01.045.376[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.01.045.380[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.01.045.383[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.01.045.387[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.01.045.390[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.01.045.393[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.01.045.396[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.01.045.400[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.01.045.403[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.01.045.406[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.01.045.409[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.01.045.412[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.01.045.415[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.01.045.418[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.01.045.422[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.01.045.425[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.01.045.428[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.01.045.433[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.01.045.436[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.01.045.440[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.01.045.447[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.01.045.450[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.01.045.454[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.01.045.457[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.01.045.460[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.01.045.464[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.01.045.467[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.01.045.471[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.01.045.476[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.01.045.480[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.01.045.483[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.01.045.491[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.01.045.494[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.01.045.498[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.01.045.501[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.01.045.505[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.01.045.508[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.01.045.512[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.01.045.516[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.01.045.520[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.01.045.527[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.01.046.597[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.05.133.614[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.05.133.617[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.05.133.617[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.05.133.620[0m [32mI [0mload_tensors:   CPU_Mapped model buffer size =   682.03 MiB
[34m0.05.133.621[0m [32mI [0mload_tensors:        SYCL0 model buffer size = 16386.94 MiB
.............................................................................................
[34m0.10.941.844[0m [32mI [0mcommon_init_result: added <|endoftext|> logit bias = -inf
[34m0.10.941.845[0m [32mI [0mcommon_init_result: added <|im_end|> logit bias = -inf
[34m0.10.941.845[0m [32mI [0mcommon_init_result: added <|fim_pad|> logit bias = -inf
[34m0.10.941.845[0m [32mI [0mcommon_init_result: added <|repo_name|> logit bias = -inf
[34m0.10.941.846[0m [32mI [0mcommon_init_result: added <|file_sep|> logit bias = -inf
[34m0.10.941.890[0m [32mI [0mllama_context: constructing llama_context
[34m0.10.941.891[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.10.941.891[0m [32mI [0mllama_context: n_ctx         = 224256
[34m0.10.941.891[0m [32mI [0mllama_context: n_ctx_seq     = 224256
[34m0.10.941.892[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.10.941.892[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.10.941.892[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.10.941.892[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.10.941.892[0m [32mI [0mllama_context: kv_unified    = false
[34m0.10.941.894[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.10.941.894[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.10.941.895[0m [32mI [0mllama_context: n_rs_seq      = 0
[34m0.10.941.895[0m [35mW llama_context: n_ctx_seq (224256) < n_ctx_train (262144) -- the full capacity of the model will not be utilized
[0m[34m0.10.941.902[0m [33mD set_abort_callback: call
[0m[34m0.10.941.942[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.10.942.983[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.10.942.984[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.10.942.984[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.10.942.986[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.10.942.991[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.10.942.991[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.10.942.991[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.10.942.991[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.10.942.992[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.10.942.992[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.10.942.992[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.10.942.992[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.10.942.995[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.10.942.995[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.10.942.995[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.10.942.995[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.10.942.996[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.10.942.996[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.10.942.996[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.10.942.996[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.10.942.996[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.10.942.996[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.10.942.996[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.10.942.997[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.10.942.997[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.10.942.997[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.10.942.997[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.10.942.997[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.10.942.998[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.10.942.998[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.10.942.998[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.10.942.998[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.10.942.999[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.10.942.999[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.10.942.999[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.10.943.000[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.10.943.000[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.10.943.000[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.10.943.000[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.10.943.000[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.10.943.001[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.10.943.001[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.10.943.001[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.10.943.001[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.10.943.001[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.10.943.001[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.10.943.001[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.10.943.001[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.10.943.002[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.10.943.002[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.10.943.002[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.10.943.002[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.10.943.003[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.10.943.003[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.10.943.003[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.10.943.003[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.10.943.005[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.10.943.005[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.10.943.005[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.10.943.005[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.10.943.005[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.10.943.005[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.10.943.005[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.10.943.006[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.10.943.006[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.10.945.672[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size = 14016.00 MiB
[34m0.11.045.352[0m [32mI [0mllama_kv_cache: size = 14016.00 MiB (224256 cells,  16 layers,  1/1 seqs), K (f16): 7008.00 MiB, V (f16): 7008.00 MiB
[34m0.11.045.353[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.11.045.354[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.11.045.356[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.11.045.357[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.11.045.358[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.11.045.358[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.11.045.358[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.11.045.359[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.11.045.359[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.11.045.359[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.11.045.359[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.11.045.359[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.11.045.359[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.11.045.360[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.11.045.360[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.11.045.360[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.11.045.360[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.11.045.361[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.11.045.361[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.11.045.361[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.11.045.361[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.11.045.361[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.11.045.361[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.11.045.362[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.11.045.362[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.11.045.362[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.11.045.362[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.11.045.362[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.11.045.362[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.11.045.363[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.11.045.363[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.11.045.363[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.11.045.363[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.11.045.363[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.11.045.363[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.11.045.364[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.11.045.364[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.11.045.364[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.11.045.364[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.11.045.364[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.11.045.364[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.11.045.365[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.11.045.365[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.11.045.365[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.11.045.365[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.11.045.365[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.11.045.365[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.11.045.366[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.11.045.366[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.11.045.366[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.11.045.366[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.11.045.366[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.11.045.366[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.11.045.367[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.11.045.367[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.11.045.367[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.11.045.367[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.11.045.367[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.11.045.367[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.11.045.368[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.11.045.368[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.11.045.368[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.11.045.368[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.11.045.368[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.11.045.369[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.11.045.369[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.11.045.369[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.11.046.821[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   149.62 MiB
[34m0.11.046.825[0m [32mI [0mllama_memory_recurrent: size =  149.62 MiB (     1 cells,  65 layers,  1 seqs  0 rs_seq), R (f32):    5.62 MiB, S (f32):  144.00 MiB
[34m0.11.046.825[0m [33mD llama_context: enumerating backends
[0m[34m0.11.046.828[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.11.046.828[0m [32mI [0msched_reserve: reserving ...
[34m0.11.046.829[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.11.048.727[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.11.048.731[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.11.048.732[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.11.049.337[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.11.049.338[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.11.049.338[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.11.049.877[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.11.049.879[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.11.050.406[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.11.050.407[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.11.051.451[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.11.052.329[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.11.053.148[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   713.02 MiB
[34m0.11.053.150[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   458.02 MiB
[34m0.11.053.150[0m [32mI [0msched_reserve: graph nodes  = 3704
[34m0.11.053.150[0m [32mI [0msched_reserve: graph splits = 2
[34m0.11.053.151[0m [32mI [0msched_reserve: reserve took 6.32 ms, sched copies = 1
[34m0.11.053.234[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.11.053.235[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.11.053.235[0m [32mI [0mcommon_init_from_params: warming up the model with an empty run - please wait ... (--no-warmup to disable)
[34m0.11.053.236[0m [33mD set_warmup: value = 1
[0m[34m0.11.053.275[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=2, n_outputs=1)
[34m0.11.053.594[0m [32mI [0m[MTP-DIAG] graph build time: 0.315 ms
[34m0.11.053.972[0m [32mI [0m[MTP-DIAG] graph alloc time: 0.377 ms
[34m0.11.053.988[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.015 ms, reused=0
[34m0.11.306.644[0m [32mI [0m[MTP-DIAG] graph compute time: 252.651 ms
[34m0.11.473.742[0m [33mD set_warmup: value = 0
[0m[34m0.11.473.755[0m [32mI [0msrv    load_model: initializing slots, n_slots = 1
[34m0.11.485.053[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 1)
[34m0.11.485.059[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.003 ms, reused=1
[34m0.11.492.085[0m [32mI [0m[MTP-DIAG] graph compute time: 7.026 ms
[34m0.11.637.948[0m [32mI [0mcommon_context_can_seq_rm: the context does not support partial sequence removal
[34m0.11.649.415[0m [35mW srv    load_model: speculative decoding will use checkpoints
[0m[34m0.11.649.418[0m [35mW common_speculative_init: no implementations specified for speculative decoding
[0m[34m0.11.649.420[0m [32mI [0mslot   load_model: id  0 | task -1 | new slot, n_ctx = 224256
[34m0.11.649.422[0m [33mD slot        reset: id  0 | task -1 | 
[0m[34m0.11.649.456[0m [32mI [0msrv    load_model: prompt cache is enabled, size limit: 8192 MiB
[34m0.11.649.456[0m [32mI [0msrv    load_model: use `--cache-ram 0` to disable the prompt cache
[34m0.11.649.456[0m [32mI [0msrv    load_model: for more info see https://github.com/ggml-org/llama.cpp/pull/16391
[34m0.11.652.630[0m [35mW srv          init: --cache-idle-slots requires --kv-unified, disabling
[0m[34m0.11.655.687[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.11.655.689[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.11.655.689[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.11.657.433[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.11.658.669[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.11.660.321[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.11.661.121[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.11.664.053[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.11.664.853[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.11.664.854[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.11.664.854[0m [33mD reasoning_start: '<think>
'
[0m[34m0.11.664.854[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.11.664.854[0m [33mD content_mode: PLAIN
[0m[34m0.11.664.854[0m [33mD content_start: ''
[0m[34m0.11.664.855[0m [33mD content_end: ''
[0m[34m0.11.664.855[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.11.664.855[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.11.664.855[0m [33mD supports_tools: true
[0m[34m0.11.664.855[0m [33mD supports_parallel_calls: true
[0m[34m0.11.664.855[0m [33mD tool_section_start: ''
[0m[34m0.11.664.855[0m [33mD tool_section_end: ''
[0m[34m0.11.664.855[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.11.664.855[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.11.664.855[0m [33mD func_name_prefix: '<function='
[0m[34m0.11.664.856[0m [33mD func_name_suffix: '>
'
[0m[34m0.11.664.856[0m [33mD func_close: '</function>
'
[0m[34m0.11.664.856[0m [33mD call_id_prefix: ''
[0m[34m0.11.664.856[0m [33mD call_id_suffix: ''
[0m[34m0.11.664.856[0m [33mD call_id_pos: 'NONE'
[0m[34m0.11.664.856[0m [33mD args_start: ''
[0m[34m0.11.664.856[0m [33mD args_end: ''
[0m[34m0.11.664.856[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.11.664.856[0m [33mD arg_name_suffix: '>
'
[0m[34m0.11.664.856[0m [33mD arg_value_prefix: ''
[0m[34m0.11.664.856[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.11.664.856[0m [33mD name_field: 'name'
[0m[34m0.11.664.857[0m [33mD args_field: 'arguments'
[0m[34m0.11.664.857[0m [33mD id_field: ''
[0m[34m0.11.664.857[0m [33mD gen_id_field: ''
[0m[34m0.11.664.857[0m [33mD parameter_order: ''
[0m[34m0.11.664.857[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.11.665.904[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Epsilon, Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.11.665.907[0m [32mI [0minit: chat template, example_format: '<|im_start|>system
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
[34m0.11.665.936[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.11.665.936[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.11.665.936[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.11.667.376[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.11.668.610[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.11.670.236[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.11.671.054[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.11.674.000[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.11.674.807[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.11.674.808[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.11.674.808[0m [33mD reasoning_start: '<think>
'
[0m[34m0.11.674.808[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.11.674.809[0m [33mD content_mode: PLAIN
[0m[34m0.11.674.809[0m [33mD content_start: ''
[0m[34m0.11.674.809[0m [33mD content_end: ''
[0m[34m0.11.674.809[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.11.674.809[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.11.674.809[0m [33mD supports_tools: true
[0m[34m0.11.674.809[0m [33mD supports_parallel_calls: true
[0m[34m0.11.674.809[0m [33mD tool_section_start: ''
[0m[34m0.11.674.809[0m [33mD tool_section_end: ''
[0m[34m0.11.674.809[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.11.674.810[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.11.674.810[0m [33mD func_name_prefix: '<function='
[0m[34m0.11.674.810[0m [33mD func_name_suffix: '>
'
[0m[34m0.11.674.810[0m [33mD func_close: '</function>
'
[0m[34m0.11.674.810[0m [33mD call_id_prefix: ''
[0m[34m0.11.674.810[0m [33mD call_id_suffix: ''
[0m[34m0.11.674.810[0m [33mD call_id_pos: 'NONE'
[0m[34m0.11.674.810[0m [33mD args_start: ''
[0m[34m0.11.674.810[0m [33mD args_end: ''
[0m[34m0.11.674.810[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.11.674.810[0m [33mD arg_name_suffix: '>
'
[0m[34m0.11.674.810[0m [33mD arg_value_prefix: ''
[0m[34m0.11.674.810[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.11.674.811[0m [33mD name_field: 'name'
[0m[34m0.11.674.811[0m [33mD args_field: 'arguments'
[0m[34m0.11.674.811[0m [33mD id_field: ''
[0m[34m0.11.674.811[0m [33mD gen_id_field: ''
[0m[34m0.11.674.811[0m [33mD parameter_order: ''
[0m[34m0.11.674.811[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.11.675.355[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.11.675.358[0m [32mI [0msrv          init: init: chat template, thinking = 1
[34m0.11.675.672[0m [33mD que    start_loop: processing new tasks
[0m[34m0.11.675.676[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.11.675.676[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.11.675.676[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.11.675.678[0m [33mD que    start_loop: update slots
[0m[34m0.11.675.685[0m [32mI [0msrv  update_slots: all slots are idle
[34m0.11.675.685[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.11.677.166[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.11.678.412[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.11.680.049[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.11.680.857[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.11.683.833[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.11.684.664[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.11.684.665[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.11.684.665[0m [33mD reasoning_start: '<think>
'
[0m[34m0.11.684.665[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.11.684.665[0m [33mD content_mode: PLAIN
[0m[34m0.11.684.665[0m [33mD content_start: ''
[0m[34m0.11.684.665[0m [33mD content_end: ''
[0m[34m0.11.684.665[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.11.684.666[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.11.684.666[0m [33mD supports_tools: true
[0m[34m0.11.684.666[0m [33mD supports_parallel_calls: true
[0m[34m0.11.684.666[0m [33mD tool_section_start: ''
[0m[34m0.11.684.666[0m [33mD tool_section_end: ''
[0m[34m0.11.684.666[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.11.684.666[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.11.684.666[0m [33mD func_name_prefix: '<function='
[0m[34m0.11.684.666[0m [33mD func_name_suffix: '>
'
[0m[34m0.11.684.666[0m [33mD func_close: '</function>
'
[0m[34m0.11.684.666[0m [33mD call_id_prefix: ''
[0m[34m0.11.684.666[0m [33mD call_id_suffix: ''
[0m[34m0.11.684.667[0m [33mD call_id_pos: 'NONE'
[0m[34m0.11.684.667[0m [33mD args_start: ''
[0m[34m0.11.684.667[0m [33mD args_end: ''
[0m[34m0.11.684.667[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.11.684.667[0m [33mD arg_name_suffix: '>
'
[0m[34m0.11.684.667[0m [33mD arg_value_prefix: ''
[0m[34m0.11.684.667[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.11.684.667[0m [33mD name_field: 'name'
[0m[34m0.11.684.667[0m [33mD args_field: 'arguments'
[0m[34m0.11.684.667[0m [33mD id_field: ''
[0m[34m0.11.684.667[0m [33mD gen_id_field: ''
[0m[34m0.11.684.667[0m [33mD parameter_order: ''
[0m[34m0.11.684.667[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.11.685.213[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.11.685.230[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.11.685.230[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.11.685.230[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.11.686.679[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.11.687.926[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.11.689.555[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.11.690.371[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.11.693.373[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.11.694.196[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.11.694.197[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.11.694.197[0m [33mD reasoning_start: '<think>
'
[0m[34m0.11.694.197[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.11.694.198[0m [33mD content_mode: PLAIN
[0m[34m0.11.694.198[0m [33mD content_start: ''
[0m[34m0.11.694.198[0m [33mD content_end: ''
[0m[34m0.11.694.198[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.11.694.198[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.11.694.198[0m [33mD supports_tools: true
[0m[34m0.11.694.198[0m [33mD supports_parallel_calls: true
[0m[34m0.11.694.198[0m [33mD tool_section_start: ''
[0m[34m0.11.694.198[0m [33mD tool_section_end: ''
[0m[34m0.11.694.198[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.11.694.199[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.11.694.199[0m [33mD func_name_prefix: '<function='
[0m[34m0.11.694.199[0m [33mD func_name_suffix: '>
'
[0m[34m0.11.694.199[0m [33mD func_close: '</function>
'
[0m[34m0.11.694.199[0m [33mD call_id_prefix: ''
[0m[34m0.11.694.199[0m [33mD call_id_suffix: ''
[0m[34m0.11.694.199[0m [33mD call_id_pos: 'NONE'
[0m[34m0.11.694.199[0m [33mD args_start: ''
[0m[34m0.11.694.199[0m [33mD args_end: ''
[0m[34m0.11.694.199[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.11.694.199[0m [33mD arg_name_suffix: '>
'
[0m[34m0.11.694.199[0m [33mD arg_value_prefix: ''
[0m[34m0.11.694.199[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.11.694.200[0m [33mD name_field: 'name'
[0m[34m0.11.694.200[0m [33mD args_field: 'arguments'
[0m[34m0.11.694.200[0m [33mD id_field: ''
[0m[34m0.11.694.200[0m [33mD gen_id_field: ''
[0m[34m0.11.694.200[0m [33mD parameter_order: ''
[0m[34m0.11.694.200[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.11.694.733[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.11.694.898[0m [33mD res  add_waiting_: add task 0 to waiting list. current waiting = 0 (before add)
[0m[34m0.11.694.899[0m [33mD que          post: new task, id = 0, front = 0
[0m[34m0.11.695.031[0m [33mD que    start_loop: processing new tasks
[0m[34m0.11.695.039[0m [33mD que    start_loop: processing task, id = 0
[0m[34m0.11.695.156[0m [32mI [0mslot get_availabl: id  0 | task -1 | selected slot by LRU, t_last = -1
[34m0.11.695.158[0m [32mI [0msrv  get_availabl: updating prompt cache
[34m0.11.695.161[0m [32mI [0msrv          load:  - looking for better prompt, base f_keep = -1.000, sim = 0.000
[34m0.11.695.165[0m [32mI [0msrv        update:  - cache state: 0 prompts, 0.000 MiB (limits: 8192.000 MiB, 224256 tokens, 8589934592 est)
[34m0.11.695.166[0m [32mI [0msrv  get_availabl: prompt cache update took 0.01 ms
[34m0.11.695.182[0m [33mD slot launch_slot_: id  0 | task -1 | launching slot : {"id":0,"n_ctx":224256,"speculative":false,"is_processing":false}
[0m[34m0.11.695.198[0m [33mD common_sampler_init: prefill token: 248045 = <|im_start|>
[0m[34m0.11.695.199[0m [33mD common_sampler_init: prefill token: 74455 = assistant
[0m[34m0.11.695.200[0m [33mD common_sampler_init: prefill token: 198 = 

[0m[34m0.11.695.201[0m [33mD common_sampler_init: prefill token: 248068 = <think>
[0m[34m0.11.695.201[0m [33mD common_sampler_init: prefill token: 198 = 

[0m[34m0.11.695.219[0m [32mI [0mslot launch_slot_: id  0 | task -1 | sampler chain: logits -> ?penalties -> ?dry -> ?top-n-sigma -> top-k -> ?typical -> top-p -> min-p -> ?xtc -> temp-ext -> dist 
[34m0.11.695.226[0m [32mI [0mslot launch_slot_: id  0 | task -1 | sampler params: 
	repeat_last_n = 64, repeat_penalty = 1.000, frequency_penalty = 0.000, presence_penalty = 0.000
	dry_multiplier = 0.000, dry_base = 1.750, dry_allowed_length = 2, dry_penalty_last_n = -1
	top_k = 40, top_p = 0.950, min_p = 0.050, xtc_probability = 0.000, xtc_threshold = 0.100, typical_p = 1.000, top_n_sigma = -1.000, temp = 0.800
	mirostat = 0, mirostat_lr = 0.100, mirostat_ent = 5.000, adaptive_target = -1.000, adaptive_decay = 0.900
[34m0.11.695.227[0m [32mI [0mslot launch_slot_: id  0 | task 0 | processing task, is_child = 0
[34m0.11.695.236[0m [33mD que    start_loop: update slots
[0m[34m0.11.695.237[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.11.695.238[0m [33mD que          post: new task, id = 1, front = 0
[0m[34m0.11.695.244[0m [32mI [0mslot update_slots: id  0 | task 0 | new prompt, n_ctx_slot = 224256, n_keep = 0, task.n_tokens = 18
[34m0.11.695.249[0m [32mI [0mslot update_slots: id  0 | task 0 | cached n_tokens = 0, memory_seq_rm [0, end)
[34m0.11.695.412[0m [33mD slot update_slots: id  0 | task 0 | main/do_checkpoint = no, pos_min = -1, pos_max = -1
[0m[34m0.11.695.413[0m [33mD srv  update_slots: decoding batch, n_tokens = 14
[0m[34m0.11.695.415[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.11.695.416[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.11.695.417[0m [33mD set_embeddings: value = 0
[0m[34m0.11.695.467[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=14, n_outputs=0)
[34m0.11.696.074[0m [32mI [0m[MTP-DIAG] graph build time: 0.554 ms
[34m0.11.696.764[0m [32mI [0m[MTP-DIAG] graph alloc time: 0.687 ms
[34m0.11.696.783[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.016 ms, reused=1
[34m0.12.061.172[0m [32mI [0m[MTP-DIAG] graph compute time: 364.384 ms
[34m0.12.061.182[0m [33mD srv  update_slots: run slots completed
[0m[34m0.12.061.183[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.12.061.184[0m [33mD que    start_loop: processing new tasks
[0m[34m0.12.061.187[0m [33mD que    start_loop: processing task, id = 1
[0m[34m0.12.061.188[0m [33mD que    start_loop: update slots
[0m[34m0.12.061.188[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.12.061.189[0m [33mD que          post: new task, id = 2, front = 0
[0m[34m0.12.061.199[0m [32mI [0mslot update_slots: id  0 | task 0 | cached n_tokens = 14, memory_seq_rm [14, end)
[34m0.12.061.312[0m [32mI [0mslot init_sampler: id  0 | task 0 | init sampler, took 0.01 ms, tokens: text = 18, total = 18
[34m0.12.061.314[0m [33mD slot update_slots: id  0 | task 0 | main/do_checkpoint = no, pos_min = 13, pos_max = 13
[0m[34m0.12.061.314[0m [33mD srv  update_slots: decoding batch, n_tokens = 4
[0m[34m0.12.061.315[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.061.315[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.061.316[0m [33mD set_embeddings: value = 0
[0m[34m0.12.061.343[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=4, n_outputs=1)
[34m0.12.061.728[0m [32mI [0m[MTP-DIAG] graph build time: 0.351 ms
[34m0.12.062.167[0m [32mI [0m[MTP-DIAG] graph alloc time: 0.436 ms
[34m0.12.062.173[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.004 ms, reused=1
[34m0.12.347.245[0m [32mI [0m[MTP-DIAG] graph compute time: 285.069 ms
[34m0.12.634.029[0m [33mD res          send: sending result for task id = 0
[0m[34m0.12.634.030[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.12.634.035[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 1, n_remaining = 15, next token: 90700 'Thinking'
[0m[34m0.12.634.036[0m [33mD srv  update_slots: run slots completed
[0m[34m0.12.634.036[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.12.634.036[0m [33mD que    start_loop: processing new tasks
[0m[34m0.12.634.038[0m [33mD que    start_loop: processing task, id = 2
[0m[34m0.12.634.039[0m [33mD que    start_loop: update slots
[0m[34m0.12.634.039[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.12.634.040[0m [33mD que          post: new task, id = 3, front = 0
[0m[34m0.12.634.042[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=90700, n_ctx = 224256, n_tokens = 18, truncated = 0
[0m[34m0.12.634.044[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.12.634.044[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.634.045[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.634.045[0m [33mD set_embeddings: value = 0
[0m[34m0.12.634.062[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m0.12.634.430[0m [32mI [0m[MTP-DIAG] graph build time: 0.330 ms
[34m0.12.634.826[0m [32mI [0m[MTP-DIAG] graph alloc time: 0.395 ms
[34m0.12.634.831[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.004 ms, reused=1
[34m0.12.648.578[0m [32mI [0m[MTP-DIAG] graph compute time: 13.744 ms
[34m0.13.036.824[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.036.825[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.036.827[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 2, n_remaining = 14, next token:  8340 ' Process'
[0m[34m0.13.036.827[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.036.828[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.036.828[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.036.830[0m [33mD que    start_loop: processing task, id = 3
[0m[34m0.13.036.831[0m [33mD que    start_loop: update slots
[0m[34m0.13.036.831[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.036.832[0m [33mD que          post: new task, id = 4, front = 0
[0m[34m0.13.036.835[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=8340, n_ctx = 224256, n_tokens = 19, truncated = 0
[0m[34m0.13.036.836[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.036.837[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.036.837[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.036.837[0m [33mD set_embeddings: value = 0
[0m[34m0.13.036.859[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 2)
[34m0.13.036.863[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.003 ms, reused=1
[34m0.13.042.528[0m [32mI [0m[MTP-DIAG] graph compute time: 5.664 ms
[34m0.13.084.091[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.084.091[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.084.093[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 3, n_remaining = 13, next token:    25 ':'
[0m[34m0.13.084.093[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.084.093[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.084.094[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.084.095[0m [33mD que    start_loop: processing task, id = 4
[0m[34m0.13.084.095[0m [33mD que    start_loop: update slots
[0m[34m0.13.084.095[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.084.096[0m [33mD que          post: new task, id = 5, front = 0
[0m[34m0.13.084.097[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=25, n_ctx = 224256, n_tokens = 20, truncated = 0
[0m[34m0.13.084.098[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.084.098[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.084.098[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.084.099[0m [33mD set_embeddings: value = 0
[0m[34m0.13.084.136[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 3)
[34m0.13.084.139[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.002 ms, reused=1
[34m0.13.089.565[0m [32mI [0m[MTP-DIAG] graph compute time: 5.425 ms
[34m0.13.132.216[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.132.217[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.132.218[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 4, n_remaining = 12, next token:   271 '

'
[0m[34m0.13.132.219[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.132.219[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.132.219[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.132.220[0m [33mD que    start_loop: processing task, id = 5
[0m[34m0.13.132.220[0m [33mD que    start_loop: update slots
[0m[34m0.13.132.220[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.132.221[0m [33mD que          post: new task, id = 6, front = 0
[0m[34m0.13.132.222[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=271, n_ctx = 224256, n_tokens = 21, truncated = 0
[0m[34m0.13.132.222[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.132.223[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.132.223[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.132.223[0m [33mD set_embeddings: value = 0
[0m[34m0.13.132.233[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 4)
[34m0.13.132.235[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.002 ms, reused=1
[34m0.13.137.625[0m [32mI [0m[MTP-DIAG] graph compute time: 5.373 ms
[34m0.13.181.043[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.181.044[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.181.045[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 5, n_remaining = 11, next token:    16 '1'
[0m[34m0.13.181.045[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.181.045[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.181.045[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.181.046[0m [33mD que    start_loop: processing task, id = 6
[0m[34m0.13.181.047[0m [33mD que    start_loop: update slots
[0m[34m0.13.181.047[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.181.047[0m [33mD que          post: new task, id = 7, front = 0
[0m[34m0.13.181.048[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=16, n_ctx = 224256, n_tokens = 22, truncated = 0
[0m[34m0.13.181.049[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.181.049[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.181.049[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.181.049[0m [33mD set_embeddings: value = 0
[0m[34m0.13.181.059[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 5)
[34m0.13.181.061[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.002 ms, reused=1
[34m0.13.186.475[0m [32mI [0m[MTP-DIAG] graph compute time: 5.414 ms
[34m0.13.230.066[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.230.067[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.230.068[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 6, n_remaining = 10, next token:    13 '.'
[0m[34m0.13.230.068[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.230.069[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.230.069[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.230.070[0m [33mD que    start_loop: processing task, id = 7
[0m[34m0.13.230.070[0m [33mD que    start_loop: update slots
[0m[34m0.13.230.070[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.230.071[0m [33mD que          post: new task, id = 8, front = 0
[0m[34m0.13.230.071[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=13, n_ctx = 224256, n_tokens = 23, truncated = 0
[0m[34m0.13.230.072[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.230.072[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.230.072[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.230.072[0m [33mD set_embeddings: value = 0
[0m[34m0.13.230.081[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 6)
[34m0.13.230.083[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.001 ms, reused=1
[34m0.13.235.626[0m [32mI [0m[MTP-DIAG] graph compute time: 5.543 ms
[34m0.13.279.592[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.279.593[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.279.594[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 7, n_remaining = 9, next token:   220 ' '
[0m[34m0.13.279.594[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.279.594[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.279.594[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.279.595[0m [33mD que    start_loop: processing task, id = 8
[0m[34m0.13.279.596[0m [33mD que    start_loop: update slots
[0m[34m0.13.279.596[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.279.596[0m [33mD que          post: new task, id = 9, front = 0
[0m[34m0.13.279.597[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=220, n_ctx = 224256, n_tokens = 24, truncated = 0
[0m[34m0.13.279.597[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.279.598[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.279.598[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.279.598[0m [33mD set_embeddings: value = 0
[0m[34m0.13.279.607[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 7)
[34m0.13.279.609[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.001 ms, reused=1
[34m0.13.285.027[0m [32mI [0m[MTP-DIAG] graph compute time: 5.417 ms
[34m0.13.329.033[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.329.034[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.329.035[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 8, n_remaining = 8, next token:  2972 ' **'
[0m[34m0.13.329.035[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.329.035[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.329.035[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.329.036[0m [33mD que    start_loop: processing task, id = 9
[0m[34m0.13.329.037[0m [33mD que    start_loop: update slots
[0m[34m0.13.329.037[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.329.037[0m [33mD que          post: new task, id = 10, front = 0
[0m[34m0.13.329.038[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=2972, n_ctx = 224256, n_tokens = 25, truncated = 0
[0m[34m0.13.329.038[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.329.039[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.329.039[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.329.039[0m [33mD set_embeddings: value = 0
[0m[34m0.13.329.048[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 8)
[34m0.13.329.050[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.002 ms, reused=1
[34m0.13.334.383[0m [32mI [0m[MTP-DIAG] graph compute time: 5.333 ms
[34m0.13.378.750[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.378.751[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.378.752[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 9, n_remaining = 7, next token:  1847 'De'
[0m[34m0.13.378.752[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.378.752[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.378.752[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.378.753[0m [33mD que    start_loop: processing task, id = 10
[0m[34m0.13.378.753[0m [33mD que    start_loop: update slots
[0m[34m0.13.378.754[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.378.754[0m [33mD que          post: new task, id = 11, front = 0
[0m[34m0.13.378.755[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=1847, n_ctx = 224256, n_tokens = 26, truncated = 0
[0m[34m0.13.378.755[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.378.755[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.378.755[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.378.756[0m [33mD set_embeddings: value = 0
[0m[34m0.13.378.765[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 9)
[34m0.13.378.766[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.002 ms, reused=1
[34m0.13.384.178[0m [32mI [0m[MTP-DIAG] graph compute time: 5.410 ms
[34m0.13.428.408[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.428.409[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.428.410[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 10, n_remaining = 6, next token:  7355 'construct'
[0m[34m0.13.428.410[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.428.411[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.428.411[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.428.412[0m [33mD que    start_loop: processing task, id = 11
[0m[34m0.13.428.412[0m [33mD que    start_loop: update slots
[0m[34m0.13.428.412[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.428.413[0m [33mD que          post: new task, id = 12, front = 0
[0m[34m0.13.428.414[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=7355, n_ctx = 224256, n_tokens = 27, truncated = 0
[0m[34m0.13.428.414[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.428.414[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.428.414[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.428.414[0m [33mD set_embeddings: value = 0
[0m[34m0.13.428.423[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 10)
[34m0.13.428.426[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.002 ms, reused=1
[34m0.13.433.842[0m [32mI [0m[MTP-DIAG] graph compute time: 5.416 ms
[34m0.13.477.988[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.477.989[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.477.990[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 11, n_remaining = 5, next token:   279 ' the'
[0m[34m0.13.477.990[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.477.991[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.477.991[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.477.992[0m [33mD que    start_loop: processing task, id = 12
[0m[34m0.13.477.992[0m [33mD que    start_loop: update slots
[0m[34m0.13.477.992[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.477.993[0m [33mD que          post: new task, id = 13, front = 0
[0m[34m0.13.477.993[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=279, n_ctx = 224256, n_tokens = 28, truncated = 0
[0m[34m0.13.477.994[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.477.994[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.477.994[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.477.994[0m [33mD set_embeddings: value = 0
[0m[34m0.13.478.003[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 11)
[34m0.13.478.005[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.002 ms, reused=1
[34m0.13.483.385[0m [32mI [0m[MTP-DIAG] graph compute time: 5.380 ms
[34m0.13.527.604[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.527.605[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.527.606[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 12, n_remaining = 4, next token:  1622 ' request'
[0m[34m0.13.527.606[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.527.606[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.527.606[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.527.607[0m [33mD que    start_loop: processing task, id = 13
[0m[34m0.13.527.608[0m [33mD que    start_loop: update slots
[0m[34m0.13.527.608[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.527.608[0m [33mD que          post: new task, id = 14, front = 0
[0m[34m0.13.527.609[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=1622, n_ctx = 224256, n_tokens = 29, truncated = 0
[0m[34m0.13.527.609[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.527.609[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.527.610[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.527.610[0m [33mD set_embeddings: value = 0
[0m[34m0.13.527.619[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 12)
[34m0.13.527.621[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.001 ms, reused=1
[34m0.13.533.022[0m [32mI [0m[MTP-DIAG] graph compute time: 5.401 ms
[34m0.13.577.302[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.577.302[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.577.303[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 13, n_remaining = 3, next token: 64700 ':**'
[0m[34m0.13.577.303[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.577.304[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.577.304[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.577.305[0m [33mD que    start_loop: processing task, id = 14
[0m[34m0.13.577.305[0m [33mD que    start_loop: update slots
[0m[34m0.13.577.305[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.577.306[0m [33mD que          post: new task, id = 15, front = 0
[0m[34m0.13.577.306[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=64700, n_ctx = 224256, n_tokens = 30, truncated = 0
[0m[34m0.13.577.307[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.577.307[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.577.307[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.577.307[0m [33mD set_embeddings: value = 0
[0m[34m0.13.577.316[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 13)
[34m0.13.577.317[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.001 ms, reused=1
[34m0.13.582.670[0m [32mI [0m[MTP-DIAG] graph compute time: 5.352 ms
[34m0.13.626.915[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.626.916[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.626.917[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 14, n_remaining = 2, next token:   561 ' The'
[0m[34m0.13.626.917[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.626.917[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.626.917[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.626.918[0m [33mD que    start_loop: processing task, id = 15
[0m[34m0.13.626.919[0m [33mD que    start_loop: update slots
[0m[34m0.13.626.919[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.626.919[0m [33mD que          post: new task, id = 16, front = 0
[0m[34m0.13.626.920[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=561, n_ctx = 224256, n_tokens = 31, truncated = 0
[0m[34m0.13.626.920[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.626.921[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.626.921[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.626.921[0m [33mD set_embeddings: value = 0
[0m[34m0.13.626.930[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 14)
[34m0.13.626.933[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.002 ms, reused=1
[34m0.13.632.558[0m [32mI [0m[MTP-DIAG] graph compute time: 5.624 ms
[34m0.13.676.306[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.676.307[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.676.308[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 15, n_remaining = 1, next token:  1156 ' user'
[0m[34m0.13.676.308[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.676.308[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.676.308[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.676.309[0m [33mD que    start_loop: processing task, id = 16
[0m[34m0.13.676.310[0m [33mD que    start_loop: update slots
[0m[34m0.13.676.310[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.676.310[0m [33mD que          post: new task, id = 17, front = 0
[0m[34m0.13.676.311[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=1156, n_ctx = 224256, n_tokens = 32, truncated = 0
[0m[34m0.13.676.312[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.676.312[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.676.312[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.676.312[0m [33mD set_embeddings: value = 0
[0m[34m0.13.676.323[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 15)
[34m0.13.676.325[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.001 ms, reused=1
[34m0.13.681.772[0m [32mI [0m[MTP-DIAG] graph compute time: 5.447 ms
[34m0.13.725.962[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.725.963[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.725.964[0m [33mD slot process_toke: id  0 | task 0 | stopped by limit, n_decoded = 16, n_predict = 16
[0m[34m0.13.725.964[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 16, n_remaining = 0, next token:  6587 ' wants'
[0m[34m0.13.725.967[0m [32mI [0mslot print_timing: id  0 | task 0 | prompt eval time =     938.77 ms /    18 tokens (   52.15 ms per token,    19.17 tokens per second)
[34m0.13.725.968[0m [32mI [0mslot print_timing: id  0 | task 0 |        eval time =    1091.94 ms /    16 tokens (   68.25 ms per token,    14.65 tokens per second)
[34m0.13.725.968[0m [32mI [0mslot print_timing: id  0 | task 0 |       total time =    2030.72 ms /    34 tokens
[34m0.13.725.969[0m [32mI [0mslot print_timing: id  0 | task 0 |    graphs reused =         15
[34m0.13.725.979[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.725.979[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.725.980[0m [32mI [0mslot      release: id  0 | task 0 | stop processing: n_tokens = 33, truncated = 0
[34m0.13.725.981[0m [33mD slot        reset: id  0 | task 0 | 
[0m[34m0.13.725.982[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.725.982[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.725.982[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.725.983[0m [33mD que    start_loop: processing task, id = 17
[0m[34m0.13.725.984[0m [33mD que    start_loop: update slots
[0m[34m0.13.725.984[0m [32mI [0msrv  update_slots: all slots are idle
[34m0.13.725.984[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.726.108[0m [33mD Parsed message: {"role":"assistant","content":"","reasoning_content":"Thinking Process:\n\n1.  **Deconstruct the request:** The user wants"}
[0m[34m0.13.726.117[0m [33mD res  remove_waiti: remove task 0 from waiting list. current waiting = 1 (before remove)
[0m[34m0.13.726.118[0m [33mD srv          stop: all tasks already finished, no need to cancel
[0m[34m0.17.545.695[0m [33mD que    start_loop: processing new tasks
[0m[34m0.17.545.703[0m [33mD que    start_loop: terminate
[0m