
**完全正确。你的理解抓住了关键：从音频系统的角度看，AI 语音 API 返回的 PCM 音频流，与 LiveKit 收到的远程用户 PCM 音频流，本质上都是可以播放的数字音频数据。**

它们的来源和控制协议不同，但进入客户端之后，可以统一处理。

这意味着我们不需要为 AI 语音和真人语音开发两套完全不同的 Audio Runtime。

## **1. 两种语音的共同数据路径**

## **Unified Audio Runtime**

**AI Voice**

Gemini Live

WebSocket

PCM chunks

**Human Voice**

LiveKit / WebRTC

RTP

Decoded PCM

**Audio Source Adapter**

- Decode / Resample
- Timestamp
- Buffer management
- Channel conversion
- Stream lifecycle

**Unified Audio Engine**

Mixer · Volume · Mute · Playback · Audio focus

**CPAL / Native Audio Output**

这里有一个重要区别：

- Gemini Live 返回的通常是 24 kHz PCM。
- Gemini 输入通常需要 16 kHz PCM。
- WebRTC 接收端通常会经历 Opus 解码、重采样等处理。

所以不能直接把所有字节拼接起来，但可以统一成标准化的音频帧接口。

[image](https://www.google.com/s2/favicons?domain=https://docs.cloud.google.com\&sz=32)

docs.cloud.google.com+1



## **2. 我建议定义统一的 Rust AudioSource Trait**

例如：

```
pub struct AudioFrame {
    pub samples: Vec<f32>,
    pub sample_rate: u32,
    pub channels: u16,
    pub timestamp: u64,
}

pub enum AudioSource {
    AiVoice,
    RemoteParticipant,
    LocalMicrophone,
    LocalPlayback,
}

pub trait AudioStream {
    async fn next_frame(
        &mut self,
    ) -> Result<Option<AudioFrame>>;
}
```

然后：

```
GeminiLiveAdapter ─────┐
                       │
LiveKitTrackAdapter ───┼──> AudioStream
                       │
CpalInputAdapter ──────┘
```

实际实现中我会使用有界异步 channel、固定大小音频 buffer 和统一时钟，而不是每个音频帧都分配一个新的 `Vec`。

另外还要区分：

- Audio Source：音频从哪里来。
- Audio Sink：音频送到哪里。
- Audio Mixer：如何混合多个来源。
- Audio Session：整个会话的生命周期。

## **3. 但有一个区别不能忽略：AI 语音有语义事件**

这是 AI 语音与真人语音最重要的差异。

Gemini Live 不只是返回音频，还会返回：

- Input transcription。
- Output transcription。
- VAD / speech state。
- Turn complete。
- Interruption。
- Tool calls。
- Session resumption。

这些事件与音频流相关，但不能全部塞进 AudioFrame。

Google 官方协议明确把音频内容和 `inputTranscription`、`outputTranscription` 等事件分开。

[image](https://www.google.com/s2/favicons?domain=https://docs.cloud.google.com\&sz=32)

docs.cloud.google.com



所以我会在 Audio Runtime 之上增加一个独立的 Conversation Event Runtime：

```
pub enum ConversationEvent {
    AudioFrame(AudioFrame),

    Transcript {
        speaker: Speaker,
        text: String,
        final_chunk: bool,
    },

    SpeechStarted,
    SpeechEnded,
    TurnCompleted,
    Interrupted,
}
```

这样 AI 和真人语音都能进入同一个 UI，但各自的语义事件仍然保留。

## **4. 最终我会采用的技术架构**

| 层                   | 技术                   |
| ------------------- | -------------------- |
| UI                  | GPUI                 |
| Text rendering      | GPUI / 可研究 Parley    |
| AI Voice            | Gemini Live Adapter  |
| Human Voice         | LiveKit Rust SDK     |
| Audio Capture       | CPAL / Native        |
| Audio Engine        | 自己的 Rust abstraction |
| Audio Transport     | WebSocket / WebRTC   |
| Conversation Events | Tokio                |
| Local Storage       | SQLite               |

**这套架构最有意思的地方**

未来你的产品可以同时支持：

1. 一个人和 Gemini 练英语。
2. 两个人进行真人语言交换。
3. AI 作为第三个参与者加入两人对话。
4. AI 实时转录双方语音。
5. AI 提供实时语法建议。
6. AI 在对话结束后生成共同学习记录。

这些功能可以共享同一套音频和事件基础设施。

## **5. 还有一个我认为值得研究的方向**

你甚至可以借鉴 Zed 的 Collaboration 架构：

把一个 Conversation 看成一个 Room。

Room 里可以有：

- Human Participant A
- Human Participant B
- AI Participant
- Transcript Stream
- Shared Context

这样以后 Public Matching 成功后，不必再设计一个完全独立的视频聊天产品。匹配成功的两个人可以直接进入同一个 Conversation Room，让 AI 作为第三方辅助交流。

**所以我现在更倾向于 GPUI + LiveKit + Gemini Live + 自研 Rust Unified Audio Runtime。**

Zed 给我们提供的是很好的实时协作工程参考，而 Gemini Live 给我们提供 AI 语音能力。真正值得自己开发的，是把两者统一起来的 Conversation Runtime。



# eva-llvm

```CMakeLists.txt

cmake_minimum_required(VERSION 3.12)
project(eval-llvm)

set(CMAKE_CXX_STANDARD 14)

# Find LLVM package
find_package(LLVM REQUIRED CONFIG)

# Set include directories
include_directories(${LLVM_INCLUDE_DIRS})
add_definitions(${LLVM_DEFINITIONS})

# Add your source files
add_executable(eval-llvm eva-llvm.cpp)

# Link against LLVM libraries
target_link_libraries(eval-llvm LLVM)
```

```eva-llvm.cpp


#include "EvaLLVM.h"

int main(int argc, char **argv) {

  std::string program = R"(
        42
    )";

  EvaLLVM vm;

  vm.exec(program);

  return 0;
}

```

```EvaLLVM.h

#ifndef EvaLLVM_h

#define EvaLLVM_h

#include "llvm/IR/IRBuilder.h"
#include "llvm/IR/LLVMContext.h"
#include "llvm/IR/Module.h"
#include <memory>
#include <system_error>

class EvaLLVM {
public:
    EvaLLVM() { moduleInit(); }

    void exec(const std::string &program) { 
        saveModuleToFile("./out.ll");
    }


private:
    void saveModuleToFile(const std::string &filename){
        std::error_code errCode;
        llvm::raw_fd_ostream outLL(filename, errCode);

        module->print(outLL, nullptr);
    } // Declare the saveModuleToFile function
    void moduleInit() {
        ctx = std::make_unique<llvm::LLVMContext>();
        module = std::make_unique<llvm::Module>("EvaLLVM", *ctx);
        builder = std::make_unique<llvm::IRBuilder<>>(*ctx);
    }

  std::unique_ptr<llvm::LLVMContext> ctx;

  std::unique_ptr<llvm::Module> module;

  std::unique_ptr<llvm::IRBuilder<>> builder;
};

#endif


```
