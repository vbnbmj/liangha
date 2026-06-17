import logging
import telegram
import random
import re
import time
from telegram import (
    Update,
    ReplyKeyboardMarkup,
    KeyboardButton,
    InlineKeyboardMarkup,
    InlineKeyboardButton,
    ChatMember
)
from telegram.ext import ApplicationBuilder, CommandHandler, MessageHandler, filters, ContextTypes

# 启用日志记录
logging.basicConfig(
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s', level=logging.INFO
)
logger = logging.getLogger(__name__)

# 配置信息
YOUR_USER_ID = 7934696876  # 替换为你的 Telegram 用户 ID
BOT_TOKEN = '7619451544:AAHp87vuzROdQ1aQAjJJm0TJmrXwA0ltkEE'  # 替换为你的机器人 token
GROUP_MAPPING = {
    "专群A39350": -1002410224622,
    # 在此添加更多群组...
}

# 自定义底部按钮
reply_keyboard = [
    [KeyboardButton("拉专群"), KeyboardButton("开公群")],
    [KeyboardButton("咨询/解封"), KeyboardButton("纠纷仲裁")],
    [KeyboardButton("买广告"), KeyboardButton("买会员")],
    [KeyboardButton("资源对接"), KeyboardButton("投诉")],
    [KeyboardButton("销群恢复"), KeyboardButton("自助解封")],
    [KeyboardButton("自助验群")],
]
markup = ReplyKeyboardMarkup(reply_keyboard, resize_keyboard=True)

# 关键词回复
keyword_replies = {
    "拉专群": "请问您跟交易方具体交易什么业务呢？\n担保流程 @dbliucheng   专群交易规则 @zhuanqun\n里面有详细的流程收费标准以及交易规则这些 ，你可以点击查看",
    "开公群": "亲，你需要开公群吗？开设什么业务类型的公群呢？",
    "咨询/解封": "你好，这里是咨询解封人工客服，请问有什么可以帮助您？",
    "纠纷仲裁": "您好，这里是纠纷仲裁对接客服，请您将遇到的问题详细描述一下方便我帮您核查。",
    "买广告": "👇亲，先看下收费标准和发布规则👇\n1:广告发布只限担保相关的内容，一条广告只限一条业务内容，内容控制在8行以内，\n2:普通供需广告300U一条，公群广告150u一条，周置顶1000U，月置顶3000U，相同广告1天之内不允许重复发布。\n3:广告内容以及个人用户名简介不能带其他担保的链接或频道，如有用户投诉，或是反馈您这个广告不走好旺担保，我们会下架广告，并且不退款的。\n4:广告一旦出售，概不退款。\n5:广告一经发布 无法撤销重发 请问要购买什么类型的广告？",
    "买会员": "你好，这里是会员板块，请问有什么可以帮助您？\n以下是我们在售的会员您可以先点击了解",
    "资源对接": "您好，这里是资源对接板块，请问你是主做什么业务，需要找什么类型的资源。",
    "投诉": "员工投诉工作时间金边8:00-20:00，有需要可以联系我们的客服 。",
    "销群恢复": "亲，请问被注销的是专群还是公群呢，群号多少，您是群负责人吗？",
    "自助解封": "此账号不需要解封。",
    "自助验群": "请输入您需要验证的群编号，如“专群A12345”“公群12345”"
}

# 存储转发消息和验证信息
forwarded_messages = {}


async def forward_to_admin(update: Update, context: ContextTypes.DEFAULT_TYPE, message_type="用户普通消息"):
    try:
        forwarded_message = await context.bot.forward_message(
            chat_id=YOUR_USER_ID,
            from_chat_id=update.message.chat_id,
            message_id=update.message.message_id
        )
        user = update.message.from_user
        forwarded_messages[forwarded_message.message_id] = {
            "user_id": user.id,
            "chat_id": update.message.chat_id,
            "username": user.username or user.first_name or user.id,
            "text": update.message.text
        }
        await context.bot.send_message(
            chat_id=YOUR_USER_ID,
            text=f"来自 {forwarded_messages[forwarded_message.message_id]['username']} 的 {message_type}: {forwarded_messages[forwarded_message.message_id]['text']}",
            reply_to_message_id=forwarded_message.message_id
        )
    except Exception as e:
        logger.exception(f"{e}")


async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.effective_chat.type == "private":
        await forward_to_admin(update, context, message_type="用户启动消息")
        await update.message.reply_text(
            "您好，这里是好旺担保24小时在线人工客服，请点击下方对应的业务板块选择您要办理的业务", reply_markup=markup)
    else:
        await update.message.reply_text("")


async def handle_group_verification(update: Update, context: ContextTypes.DEFAULT_TYPE, group_name: str):
    """处理群组验证流程（严格成员检查版本）"""
    if group_name not in GROUP_MAPPING:
        await update.message.reply_text("❌ 无效的群组名称，请检查后重试。")
        return

    group_id = GROUP_MAPPING[group_name]
    user = update.message.from_user

    try:
        # 严格检查用户是否在群组中
        member = await context.bot.get_chat_member(group_id, user.id)
        if member.status in [ChatMember.LEFT, ChatMember.BANNED]:
            raise telegram.error.BadRequest("User not in group")

        # 生成6位随机验证码
        verification_code = str(random.randint(100000, 999999))

        # 存储验证信息（有效期10分钟）
        context.user_data['verification'] = {
            'code': verification_code,
            'group_id': group_id,
            'timestamp': time.time()
        }

        # 发送验证按钮到群组
        keyboard = InlineKeyboardMarkup([[
            InlineKeyboardButton(
                "获取验证码",
                callback_data=f"verify_{user.id}_{verification_code}"
            )
        ]])

        await context.bot.send_message(
            chat_id=group_id,
            text=f"尊敬的用户 @{user.username} 请点击下方按钮获取验证码核对本群真假，其他用户点击按钮无效！",
            reply_markup=keyboard
        )

        await update.message.reply_text(f"系统检测：专群A39350 存在，您在该群中；\n本群交易员 @hao258bot\n验群方法一：\n1、点开交易员资料页，查看与交易员共同群组，确认真群。\n验群方法二：\n1、点击开始验群按钮，专群机器人 @he444bot 会立即在群内@您，并在群内发送一个只有您可以点击的验证按钮，点击可以获取验证码。\n2、请仔细核对验证码、验证时间和群内官方人员，谨防被骗。\n3、验证成功后请将真群置顶或分组，谨防骗子复制假群行骗。\n4、每次验群冷却时间为10分钟。\n\n【退出自助验群或咨询其他业务，请点击 /start 】")

    except telegram.error.BadRequest as e:
        error_msg = str(e).lower()
        if any(keyword in error_msg for keyword in ["user not found", "user not in group"]):
            await update.message.reply_text("系统检测：专群A39350存在，但您并不在该群中!\n\n【退出自助验群或咨询其他业务，请点击 /start 】")
        else:
            await update.message.reply_text("⚠️ 检查群组状态时出错，请稍后重试。")
    except telegram.error.Forbidden:
        await update.message.reply_text("❌ 机器人不在该群组中或没有权限，无法进行验证。")
    except Exception as e:
        logger.error(f"验证过程中出错：{e}")
        await update.message.reply_text("⚠️ 验证失败，请稍后重试。")


async def handle_text(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.effective_chat.type == "private":
        text = update.message.text

        # 匹配群组名称格式（专群A+数字 或 公群+数字）
        if match := re.match(r'^(专群A\d+|公群\d+)$', text):
            await handle_group_verification(update, context, match.group())
            return

        if text in keyword_replies:
            await forward_to_admin(update, context, message_type="用户关键词消息")

            if text == "买会员":
                # 创建内联按钮（2个一组，共4组）
                buttons = [
                    [
                        InlineKeyboardButton("求职招聘交流群", callback_data="member_gold"),
                        InlineKeyboardButton("站长交流群", callback_data="member_platinum")
                    ],
                    [
                        InlineKeyboardButton("账户/账号交流群", callback_data="member_diamond"),
                        InlineKeyboardButton("美工/搭建/程序员群", callback_data="member_enterprise")
                    ],
                    [
                        InlineKeyboardButton("黑客交流群", callback_data="member_vip1"),
                        InlineKeyboardButton("盘总交流群", callback_data="member_vip2")
                    ],
                    [
                        InlineKeyboardButton("VIP交流群", callback_data="member_custom"),
                        InlineKeyboardButton("高级客户交流群", callback_data="member_more")
                    ]
                ]
                reply_markup = InlineKeyboardMarkup(buttons)
                await update.message.reply_text(
                    keyword_replies[text],
                    reply_markup=reply_markup
                )
            else:
                await update.message.reply_text(keyword_replies[text])
        else:
            await forward_message(update, context)


async def forward_message(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await forward_to_admin(update, context)
    await update.message.reply_text("")


async def reply_to_user(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.message.reply_to_message and update.message.text.startswith("/n"):
        try:
            replied_message_id = update.message.reply_to_message.message_id
            original_message_info = forwarded_messages.get(replied_message_id)

            if original_message_info:
                reply_text = update.message.text[2:].strip()
                if reply_text:
                    await context.bot.send_message(
                        chat_id=original_message_info["chat_id"],
                        text = f"业务咨询客服:\n{reply_text}"
                    )
                    await update.message.reply_text("✅ 回复已发送")
                    del forwarded_messages[replied_message_id]
                else:
                    await update.message.reply_text("⚠️ 回复内容不能为空")
            else:
                await update.message.reply_text("⚠️ 找不到对应消息")

        except Exception as e:
            logger.exception(f"回复用户时出错：{e}")
            await update.message.reply_text("⚠️ 回复发送失败")
    elif update.message.reply_to_message:
        await update.message.reply_text("💡 请使用 /n 开头进行回复，例如：/n 你的回复内容")


async def button_callback(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()

    # 处理会员套餐选择
    if query.data.startswith("member_"):
        package_type = query.data.split("_")[1]
        package_names = {
            "gold": "本群为用户提供求职信息交流平台，用户可免费进群，本群严禁发布任何与求职招聘无关信息，违规者一次直接T出，付费解封。",
            "platinum": "站长可免费进群 其他用户188u门票入群。本群为各大网站站长交流群，他们都是拥有独立域名网站的个人，在群内都可以获得交流且都是成熟的技术团队。",
            "diamond": "50u门票入群，业内人士可免费进群。不限地区，账户资源你都可以在本群找到",
            "enterprise": "美工、搭建技术、程序员免费进群，其他用户188u门票入群",
            "vip1": "黑客免费入群，其他用户188u门票入群",
            "vip2": "盘口搭建、运营、推广等相关经验技术交流，进群需要付费588u，且需要验证是否有开过盘口，群内请良好交流，严禁人身攻击骂人，如果发现不是盘总混入，管理有权t出，且不退门票费。",
            "custom": "VIP门票200U\n外群骗子/机器人较多，人员复杂，加入内部群有保障，当前群内4万多人资源丰富，且大多都是在平台交易过的用户。\n免费进群\n一、在公群交易成功提供\n1、 公群交易记录，交易流水满5000u以上证明（群内交易下发截图）\n2、@gqbaobei_bot 点击【我的报备】显示所有报备记录的截图。\n二、在专群交易成功提供交易群视频核实：\n1、点击交易群里置顶里面的交易详情带有供需方负责人的用户名，要明确看到@出来的负责人用户名 \n2、点击交易群里好旺官方人员用户信息（显示用户名和个人简介）\n3、交易群内的交易流水，下发记录证明【交易金额最低2000U】（只有双方负责人才可以免费申请进，一个群只有供需负责人各一个名额，多次换需不予赠送）\n⚠️赠送的门票为一次性门票，后续任何理由换号进群不予办理⚠️",
            "more": "进高级用户交流群：888U/位\nSVIP 群内客户可享专属工作人员对接，获取各类资源推荐，帮您对接高质量交易方，可以更快更有效地拓展您的业务。\n群内专属客服高效服务，随时为您解决问题！ 之外还可以享受以下特殊福利\n1.可享受查档公群/TRX公群优先开群资格（详情咨询 @hwtb333）\n2.优先安排接手退押老群的权利\n3.可免费加入平台任意一个付费资源群（VIP/盘总群除外）\n4.可参与领取汇旺娱乐188U额度的彩金\n5.可以找小赵对接发布资源信息\n6.高级用户拉专群交易，优先处理群内交易。\n7.群内如有客户有纠纷，拉群，开公群等业务需要，高级专属客服第一时间对接到位。\n8.高级群客户，如在好旺有公群，每月赠送一条扶持广告。扶持广告优先发布，避免排队。"
        }
        name = package_names.get(package_type, "未知套餐")
        await query.edit_message_text(
            text=f"{name}"
        )
        return

    # 原有验证处理逻辑
    if query.data.startswith("verify_"):
        try:
            _, user_id_str, code = query.data.split('_')
            user_id = int(user_id_str)

            if query.from_user.id != user_id:
                await query.answer("只有请求验证的用户可以操作此按钮！", show_alert=True)
                return

            verification_info = context.user_data.get('verification', {})
            if not verification_info:
                await query.answer("未找到验证信息，请重新发起验证。", show_alert=True)
                return

            if time.time() - verification_info.get('timestamp', 0) > 600:
                await query.answer("验证码已过期，请重新发起验证。", show_alert=True)
                return

            if code != verification_info.get('code'):
                await query.answer("验证码不匹配，请重新验证。", show_alert=True)
                return

            try:
                member = await context.bot.get_chat_member(
                    verification_info['group_id'],
                    user_id
                )
                if member.status in [ChatMember.LEFT, ChatMember.BANNED]:
                    raise telegram.error.BadRequest("User left the group")
            except telegram.error.BadRequest:
                await query.answer("验证失败：您需要保持在群组中才能完成验证", show_alert=True)
                return

            await query.edit_message_text(f"✅ 验证成功！用户 {user_id}\n验证码：{code}")
            await context.bot.send_message(
                chat_id=user_id,
                text=f"验证成功，专群机器人 @hwkf1_bot 已经在真群内@您\n群组：{list(GROUP_MAPPING.keys())[list(GROUP_MAPPING.values()).index(verification_info['group_id'])]}\n验证码：{code}"
            )
            context.user_data.pop('verification', None)

        except Exception as e:
            logger.error(f"验证回调处理出错：{e}")
            await query.answer("⚠️ 验证过程中出现错误，请重试。")


def main():
    application = ApplicationBuilder().token(BOT_TOKEN).build()

    application.add_handler(CommandHandler("start", start))
    application.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle_text))
    application.add_handler(MessageHandler(filters.REPLY & filters.TEXT, reply_to_user))
    application.add_handler(telegram.ext.CallbackQueryHandler(button_callback))

    application.run_polling()


if __name__ == '__main__':
    main()
